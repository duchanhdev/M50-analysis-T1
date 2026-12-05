# M50 — Lý thuyết cấu trúc & quản lý

> Tài liệu này là **nền tảng thiết kế** cho đề tài M50 (End-to-End Human-in-the-Loop Annotation Lab).
> Mọi thứ trong repo phải trả lời được 1 trong 3 câu hỏi ở Phần 1. Không có ngoại lệ.

> ✅ **Bản chuẩn: `kien-truc-m50.html` (v2.2).** Bản Markdown này đã đồng bộ với bản HTML.
>
> **4 luật cốt lõi (không có ngoại lệ):**
> 1. **1 lô ảnh = 1 dataset repo riêng** — chứa `eval/`, `test/`, `gold/`, `pool/`, `runs/`, `releases/`, `models/` của riêng lô đó.
> 2. **eval / test / gold mỗi lô RIÊNG BIỆT**, phản ánh class mix / tỉ lệ / cảnh của đúng lô đó. **Không dùng chung eval giữa các lô.**
> 3. **1 bộ code chạy N lô** — code repo *stateless*, không chứa dữ liệu / nhãn / checkpoint / số đo của lô nào.
> 4. **Version model qua các vòng nằm trong dataset repo của lô đó** (`lot_001/models/vN/`), không ở gốc code repo.

---

## PHẦN 0: MỐC CHU TRÌNH

```
 ┌────────────────────────────────────────────────────────────┐
   │                    CHU TRÌNH M50                          │
   └────────────────────────────────────────────────────────────┘
      │
      ▼
 [S0] INGEST ────────────────────────────────────────────────┐
   │  ảnh khách đưa            → lot_001/incoming/images/       │
   │  data_manifest.csv        → lot_001/lot.yaml              │
   │  class_distribution.csv   → lot_001/class_distribution.csv│
   ▼                                                            │
 [S1] TÁCH BỘ ĐO CỦA LÔ + CHỌN MẪU VÒNG 1                   │
   │  ★ eval/ (150) + test/ (100) + gold/ (200) — LÁT THEO   │
   │    class histogram CỦA LÔ NÀY, đóng băng từ vòng 1      │
   │  500 ảnh từ pool/  → lot_001/runs/r1/picks.csv         │
   │  split_val.csv + exclude.json → lot_001/                │
   ▼                                                            │
 [S2] PRE-LABEL bằng model v_k                                │
   │  scores.csv → lot_001/runs/rN/prelabel_ref.yaml              │
   │  upload ảnh + box vào CVAT                                │
   ▼                                                            │
 [S3] GÁN TAY TRONG CVAT                                      │
   │  log thời gian → lot_001/logs/annot_time.csv            │
   │  export nhãn thô → lot_001/runs/r1/labels_raw/          │
   ▼                                                            │
 [S4] QC GATE  (CỔNG CHẶN)                                   │
   │  rule-based → lot_001/logs/qc_report.csv                 │
   │  gold set   → lot_001/logs/gold_result.csv                │
   │  agreement  → lot_001/logs/agreement.json                 │
   │  FAIL → quay lại S3 (rework) · PASS → ↓                   │
   ▼                                                            │
 [S5] RELEASE + TRAIN                                         │
   │  labels + provenance + manifest → lot_001/releases/vN/     │
   │  train từ (r1 ∪ … ∪ rN)  → lot_001/models/vN/            │
   │  đo mAP trên lot_001/eval/ → lot_001/models/vN/metrics.json│
   ▼                                                            │
 [S6] CHỌN HARD CASE VÒNG SAU                                 │
   │  score pool (loại ảnh đã gán + eval/test/gold)             │
   │  → lot_001/runs/rN+1/picks.csv                            │
   │  → lot_001/runs/rN+1/scores_top.csv                        │
   └────────────────────────────────────────────────────────────┘
```

**S4 là cổng chặn.** Qua được mới được tạo `releases/rN/`. Đó là lý do tồn tại 2 vùng nhãn:

| Vùng | Nội dung | Ai dùng |
|---|---|---|
| `lot_001/runs/r1/labels_raw/` | nhãn **thô** (người vẽ ra, chưa kiểm) | N4 (QC) |
| `lot_001/releases/rN/labels/` | nhãn **sau QC** (được phép train) | N3 (train), N5 (đọc) |

---

## PHẦN 1: BÀI TOÁN & 4 CÂU HỎI PHẢI TRẢ LỜI

### 1.1. Bài toán trong 1 câu

> **Xây hệ thống gán nhãn ảnh có vòng lặp: dùng chính model đang huấn luyện để đoán box trước, cho người sửa — để gán cùng một tập ảnh nhanh hơn và rẻ hơn, mà chất lượng nhãn không bị giảm.**

### 1.2. Mục tiêu & không phải mục tiêu

| Mục tiêu | KHÔNG phải mục tiêu |
|---|---|
| Chi phí gán / frame **giảm** | Làm model giỏi nhất |
| Chất lượng nhãn **không giảm** | Gán nhiều ảnh hơn |
| Vòng lặp **tích luỹ** giá trị | Tối ưu cho tập 20k cụ thể |
| Tái lập được | Dùng 2 model để disagreement (đó là *công thức*, không phải mục tiêu) |

**Hệ quả:** model là **hệ quả** của labeling tốt, không phải đích. Mọi thứ phục vụ "làm model giỏi" đều lạc.

### 1.3. 4 câu hỏi bằng chứng

| # | Câu hỏi | Đo ở đâu | Loại bằng chứng |
|---|---|---|---|
| **Q1** | Chi phí gán có thực sự giảm? | **tập gán** | thời gian paired + số box phải sửa |
| **Q2** | Chất lượng nhãn cuối có đúng? | **tập gán** | rule 100% box + gold set + CI + provenance |
| **Q3** | Chất lượng model có tụt? Vòng lặp có ích? | **tập eval tách riêng** | mAP v0→v1→v2 + ΔmAP 2 nhánh |
| **Q4** | Tái lập được? Điều tra vấn đề ra sao? | **git** | tag + manifest + provenance + state |

**Nguyên tắc:** Q1, Q2 đo trên tập gán. Q3 đo trên tập eval. **Không được trộn** — đó là nguồn gốc của mọi hiểu lầm.

---

## PHẦN 2: LUẬT SINH CẤU TRÚC (3 luật, không ngoại lệ)

> **R1 — Vị trí file do *dữ liệu* quyết định, không do script quyết định.**
> File mô tả dataset nằm cạnh dataset, không nằm trong thư mục của người tạo ra nó.
> → `lot_001/lot.yaml`, **không** phải `01_data_preparation/metadata/`.
>
> **R2 — Sinh ra ở đâu, đọc ở đó, đó là 1 chỗ.**
> Không file nào được ghi ở 2 nơi.
> → `metrics/` tổng hợp, **không** có `04_model_training/metrics/`.
>
> **R3 — Tạo lại được → không commit. Không tạo lại được → phải commit.**
> Ảnh tải lại được → `.gitignore`. Nhãn chỉ con người làm được → **phải commit**.

> **R4 — 1 lô = 1 dataset repo. Mọi thứ của lô nằm trong repo của lô đó.**
> Không có gì "của lô" mà nằm ở code repo.
> → `lot_001/models/v1/` **không** phải `versions/v1/` ở gốc code repo.

**Hệ quả trực tiếp:**
- Bỏ `lot_001/train_seed/` → `releases/vN/manifest.csv` đã có `source_path`, tạo thêm thư mục ảnh là copy thừa.
- Bỏ `versions/` ở gốc code repo → chuyển thành `lot_001/models/{v0,v1,v2}/` (R4).
- Bỏ `04_model_training/metrics/` → theo R2.
- Bỏ `pipeline/state.json` ở code repo → mỗi lô có state riêng trong dataset repo của lô đó.
- Bỏ `03_annotation_qc/logs/` ở code repo → logs là dữ liệu của lô → `lot_001/logs/`.

---

## PHẦN 3: BỘ ĐO CỦA LÔ — 4 TẬP, RIÊNG THEO TỪNG LÔ

**Nguyên tắc:** *trong 1 lô thì dùng chung, giữa 2 lô thì không chia sẻ gì cả.*

| Tập | Vai trò | Có GT | Được dùng để quyết định gì? | Thuộc về |
|---|---|---|---|---|
| `split_val.csv` | **Val** | ✅ | ✅ early stopping, chọn `best.pt` | **lô** |
| `eval/` | **Eval** | ✅ | ❌ chỉ báo cáo | **lô** |
| `test/` | **Test** | ✅ | ❌ giữ lại, generalize check | **lô** |
| `gold/` | **Gold** | ✅ | ❌ giấu khỏi người gán, đo lỗi | **lô** |

Tất cả 4 tập **đóng băng từ vòng 1** của lô đó và **dùng lại cho mọi vòng của chính lô đó**.
→ Đó là lý do mAP `v0→v1→v2` của 1 lô **so sánh được** (cùng 150 ảnh, cùng seed).

> ⚠️ **Không dùng eval của lô 1 làm eval của lô 2** — đó là lối *rò rỉ chéo lô*.
> Muốn so 2 lô thì dùng **anchor set** (1 tập nhỏ đóng băng từ đầu dự án, đại diện toàn hệ thống) làm mốc —
> nhưng anchor **không** dùng để chọn checkpoint, không dùng làm điều kiện dừng, không đưa vào train.

### 3.1. Val là BẮT BUỘC (sửa lại hiểu lầm cũ)

Đề bài fix hyperparams ⇒ *không tune siêu tham số*. Nhưng **train YOLO/RT-DETR luôn cần val**
(early stopping, chọn `best.pt`). Không rò rỉ **không** đến từ việc "không có val",
mà đến từ **nguyên tắc tách 2 vai trò**:

- **Val** = nơi dùng để *quyết định* → dùng để tune ⇒ có rò rỉ *có kiểm soát* ⇒ **không dùng để báo cáo**.
- **Eval** = nơi *báo cáo* → **đóng băng**, không bao giờ tham gia quyết định ⇒ số mAP trên eval là số trung thực.

Val được cắt **1 lần** từ dữ liệu đã gán của lô đó (khoảng 20% ≈ 250 ảnh), rồi **đóng băng**.

### 3.2. Hệ quả bắt buộc: stopping criteria

```
Dừng vòng lặp khi:  chi phí/frame tăng lại (hiệu suất giảm)
              HOẶC:  hard-case yield không còn cao
              HOẶC:  hết ngân sách gán
   ❌ KHÔNG dùng:  mAP eval đạt ngưỡng   ← làm eval mất trung lập
```

### 3.3. Bộ đo của lô lấy từ đâu — theo đúng class mix của lô

| | Nguồn | Quy tắc |
|---|---|---|
| `eval/` | ảnh có GT sẵn (nguồn khách đưa) | 150 ảnh, **lát theo class histogram của lô** |
| `test/` | ảnh có GT sẵn | 100 ảnh, **lát theo class histogram của lô** |
| `gold/` | ảnh có GT sẵn, đã verify | 200 ảnh, **lát theo class histogram của lô** |
| `split_val.csv` | ảnh **đã gán** của lô | cắt 1 lần từ release, seed cố định, đóng băng |

> **Vì sao phải lát theo class histogram của lô?**
> Nếu gold của lô lấy ngẫu nhiên từ BDD100K thì class hiếm của lô đang gán sẽ không xuất hiện trong gold
> → đo lỗi ở class hiếm = 0 (giả) → kết luận chất lượng sai.

**Quy trình (N1, làm sớm nhất — mọi người khác phụ thuộc):**
```
1. Tính class histogram + scene mix của lô (từ manifest của lô)
2. Lát theo tỉ lệ đó: eval 150 ảnh · test 100 ảnh · gold 200 ảnh
3. Ghi eval_manifest.csv / test_manifest.csv / gold_manifest.csv (kèm class_histogram, seed)
4. Ghi exclude.json: eval_ids ∪ test_ids ∪ gold_ids ∪ val_ids
5. Test tự động: assert eval_ids ∩ pool_ids == ∅
```

---

## PHẦN 4: QUẢN LÝ DATASET — 2 LỚP VERSION

### 4.1. Version lưu gì: **NHIÃN, không lưu ẢNH**

| | Copy ảnh | Chỉ lưu manifest + labels |
|---|---|---|
| v1→v2 (1500 ảnh) | +1.5 GB | +2 MB |
| 3 version × 20k | +20 GB | +150 MB |
| Tính lại khi ảnh bị sửa | phải copy lại | sửa 1 dòng CSV |

Ảnh giống nhau mọi vòng (cùng file gốc). Chỉ **nhãn** thay đổi. → Copy ảnh là lãng phí.

**Nhãn thì rẻ:**
```
1 ảnh ≈ 60 bytes nhãn text
20k ảnh ≈ 1.2 MB
v1 + v2 + v3 ≈ 4 MB
```
4 MB để có reproducibility → cực rẻ.

### 4.2. 2 lớp version

| | **Lớp 1: `lot_001/releases/vN/`** | **Lớp 2: `lot_001/snapshots/vN/`** |
|---|---|---|
| Chứa | nhãn ảnh **gán lần đầu** ở vòng N | **toàn bộ** nhãn sau vòng N (= r1∪r2∪…) |
| Dung lượng | r2 = chỉ 250 ảnh | v2 = 750 ảnh |
| Dùng để | **truy vết**: ai gán, vòng nào, QC ra sao | **tái lập**: train lại model vN → ra kết quả y hệt |
| Câu hỏi | *"Ảnh X ai gán, vòng nào?"* | *"Train lại v2 dùng đúng dataset nào?"* |

> **Ghi chú thực tế:** với 2 vòng demo, `r1 ∪ r2` chính là dataset của v2 → **có thể bỏ lớp 2** và suy ra bằng phép hợp. Lớp 2 chỉ cần khi số vòng nhiều hoặc cần snapshot bất biến theo model.

### 4.3. `manifest.csv` — truy vết 1 ảnh

```csv
image_id,round,annotator,reviewer,annot_time_s,n_boxes,
prelabel_version,qc_verdict,gold_check,
raw_label_path,final_label_path,labeled_at
bdd_00001.jpg,1,N1,N4,42.3,7,v0,PASS,PASS,
lot_001/runs/r1/labels_raw/bdd_00001.txt,lot_001/releases/v1/labels/bdd_00001.txt,2026-12-08T09:12:00
```

Cần **cả** `raw_label_path` và `final_label_path` → biết QC đã sửa gì.

### 4.4. `provenance.csv` — truy vết 1 BOX

Nhãn cuối có **3 nguồn gốc**:

| Mã | Nguồn | Ai chịu trách nhiệm | Rủi ro |
|---|---|---|---|
| **H** | người vẽ tay | người | thấp |
| **A** | model đoán, người **giữ nguyên** | ⚠️ **model** | ⚠️ **cao** |
| **E** | model đoán, người sửa | người | thấp |

**Loại A là điểm mấu chốt:** rule-based **không bắt được** (box trông đúng), người gán **không hề để ý** (vì nó đẹp). Chỉ **gold set** mới có đáp án để phát hiện.

```csv
image_id,box_idx,class_name,origin,action,prelabel_model,prelabel_conf,edited_by,edit_time_s
bdd_00777,0,car,prelabel,accepted,v1,0.91,N3,
bdd_00777,1,person,prelabel,accepted,v1,0.62,N3,
bdd_00777,2,rider,prelabel,edited,v1,0.44,N3,8.2
bdd_00777,3,train,human,drawn,,,N3,11.5
```

**Cách lấy:** attribute của CVAT trên shape (`origin`, `action`) → export XML có sẵn → parse ra CSV. Người gán đã phải click vào box → **không tốn công thêm**.

---

## PHẦN 5: CẤU TRÚC GIT — 1 CODE REPO + 1 DATASET REPO / LÔ

### 5.1. 3 lớp vật lý — không trộn

```
┌──────────────────────────────────────────────┐
│ ① CODE REPO (duy nhất)                      │
│   HITL-Active-Learning-Lab/  (GitHub)        │
│   pipeline + config + registry              │
│   ❌ KHÔNG ảnh, KHÔNG nhãn, KHÔNG checkpoint │
└──────────────────────────────────────────────┘
        ↕ config.yaml + datasets.lock.json
┌──────────────────────────────────────────────┐
│ ② DATASET REPO — 1 RIÊNG CHO MỖI LÔ        │
│   ml-data/lot_001.git   (git riêng)          │
│   ml-data/lot_002.git   (git riêng)          │
│   eval/ test/ gold/ pool/ runs/ releases/    │
│   models/  ← model qua các vòng của lô này  │
└──────────────────────────────────────────────┘
        ↕ uri
┌──────────────────────────────────────────────┐
│ ③ OBJECT STORE (S3/MinIO) — không lên git   │
│   ảnh gốc ~4 GB/lô · weights checkpoint     │
└──────────────────────────────────────────────┘
```

> **1 lô = 1 dataset repo** là cách chuẩn trong công ty: ai cần đọc lô nào thì clone lô đó;
> team không chạy lô nào thì không cần thấy nó; ACL tách được theo lô.

### 5.2. Code repo — stateless, dùng cho MỌI lô

```
HITL-Active-Learning-Lab/
├── README.md                    ← cửa: bài toán + bảng kết quả + lệnh chạy
├── config.yaml                  ← 1 nguồn tham số cho TOÀN HỆ (kể cả danh sách lô)
├── datasets.lock.json           ← pin dataset repo + version của từng lô (tương đương dvc.lock)
├── Makefile                     ← make setup / make demo / make test
├── requirements.txt
├── .gitignore                   ← ảnh + weights + file tạo lại được
│
├── 01_data_preparation/scripts/                   [S0][S1]
│   └── download_bdd.py · make_eval_set.py · chon_mau.py · dedup.py
├── 02_auto_labeling/                              [S2]
│   ├── scripts/{prelabel.py, backbones.py}
│   ├── configs/{yolo11n.yaml, rtdetr_r18.yaml}
│   ├── guideline/annotation_guideline.md      ← 1 trang cho người gán
│   └── report.md
├── 03_annotation_qc/                              [S3][S4] ★ CHI PHÍ + ★ CHẤT LƯỢNG
│   ├── scripts/{export_cvat.py, qc.py, gold_check.py, agreement.py}
│   └── rules/qc_rules.yaml                   ★ QUY TẮC — chung cho mọi lô
├── 04_model_training/scripts/                     [S5]
│   └── train.py · evaluate.py · compare_branches.py
├── 05_active_learning/scripts/                    [S6] ★ GIÁ TRỊ VÒNG LẶP
│   └── score.py · disagreement.py · rank.py · pick_hardcase.py
│
├── pipeline/
│   ├── run_pipeline.py          ← entrypoint: --lot <lot_id> --run N
│   └── stages/{s0..s6}.py
├── model_registry/
│   └── registry.yaml            ← CHỈ MỤC con trỏ, KHÔNG chứa weights, KHÔNG chứa lô
├── metrics/                      ← ★ TỔNG HỢP TOÀN HỆ (có cột lot_id)
│   ├── summary.json
│   ├── annot_time_summary.csv   ← time_saved %, cost/frame, ngoại suy
│   ├── label_quality.csv        ← rule 100%, gold err, CI95, verdict
│   ├── eval_results.csv         ← mAP v0/v1/v2 — CỘT DỰA theo lô
│   └── hardcase_yield.csv       ← ΔmAP hard case vs random
├── registry/
│   ├── datasets.csv             ← lot_id, version, uri, n_images, git_sha, created_at
│   └── exclude_global.json      ← hợp exclude mọi lô (chống rò rỉ chéo lô)
├── tests/{test_no_leakage.py, test_qc.py, test_dedup.py}
├── dashboard/index.html
└── reports/{final_report.md, slides/index.html}
```

### 5.3. Dataset repo của 1 lô — tự chứa

```
ml-data/lot_001/                            ← git repo RIÊNG của lô 001
├── README.md
├── lot.yaml                        class_schema, class_prior, budget, deadline
├── incoming/images/                ảnh khách đưa — 1 NƠI DUY NHẤT   .gitignore
│
├── eval/                           [S1] ★ RIÊNG CỦA LÔ NÀY
│   ├── images/                     .gitignore
│   ├── labels/                     ✅ GT — đóng băng từ vòng 1
│   └── eval_manifest.csv           ✅ id, class_histogram, seed, scene_mix
├── test/                           [S1] ★ RIÊNG CỦA LÔ NÀY
│   ├── images/                     .gitignore
│   ├── labels/                     ✅ GT — đóng băng từ vòng 1
│   └── test_manifest.csv           ✅ id, class_histogram, seed
├── gold/                           [S4] ★ RIÊNG CỦA LÔ NÀY
│   ├── images/                     .gitignore  (giấu khỏi người gán)
│   ├── labels/                     ✅ GT — đáp án để kiểm chứng
│   └── gold_manifest.csv           ✅ id, class_histogram, scene_mix, verified_at
│
├── pool/                           ← ảnh CHƯA gán của lô này
│   ├── images/                     .gitignore  ⚠ KHÔNG copy — trỏ về incoming/
│   └── pool.csv                    ✅ DANH SÁCH id + path + class_prior
│
├── runs/                           ← MỖI VÒNG = 1 THƯ MỤC
│   ├── r1/
│   │   ├── picks.csv               ✅ ảnh đã chọn + LÝ DO
│   │   ├── jobs.csv                ✅ chia job × 100 frame
│   │   ├── labels_raw/             ✅ nhãn thô (CHƯA QC)
│   │   ├── status.json             ✅ assigned→qc_pass|qc_fail|hold
│   │   ├── batch.json              ✅ prelabel_model, assignee, gold_ids
│   │   └── prelabel_ref.yaml       ✅ con trỏ tới prelabel trong object store
│   └── r2/ { ... }                 ← dùng LẠI eval/test/gold của lô này
│
├── releases/                       [S5] ★ VERSION NỘI DUNG CỦA LÔ
│   └── v1/
│       ├── labels/*.txt            ✅ nhãn sau QC
│       ├── provenance.csv          ✅ 1 dòng / BOX (origin, action)
│       ├── manifest.csv            ✅ 1 dòng / ẢNH (7 khóa truy vết)
│       ├── split_train.csv         ✅ cắt 1 lần rồi ĐÓNG BĂNG
│       ├── split_val.csv           ✅ ★ val riêng — dùng LẠI mọi vòng
│       └── RELEASE_NOTES.md
│
├── models/                         [S5] ★ VERSION MODEL QUA CÁC VÒNG CỦA LÔ NÀY
│   ├── v0/
│   │   ├── train_meta.yaml         ✅ dataset_ref, seed, hyperparams, base_model
│   │   ├── metrics.json            ✅ ★ mAP đo trên eval/ CỦA LÔ NÀY
│   │   └── weights_ref.yaml        ✅ uri (object store) + sha256 — weights KHÔNG lên git
│   └── v1/ { ... }                 ← vòng 2 của lô này, đo lại trên CÙNG eval/
│
├── logs/                           ✅ annot_time · qc_report · gold_result
└── metrics/                       ✅ label_quality · prelabel_quality (RIÊNG LÔ)

ml-data/lot_002/  { cấu trúc TƯƠNG ĐƯƠNG }   ← KHÔNG CHIA SẺ GÌ VỚI LÔ 1
ml-data/anchor/    ← MỐC SO SÁNH giữa các lô, không thuộc lô nào
```

### 5.4. ★ LUẬT VÀNG — 1 câu hỏi cho mọi artifact

> **"File này thuộc về lô nào?"**
>
> • **"Không lô nào"** → không được nằm trong dataset repo của lô nào → để ở **code repo**.
> • **"Lô A"** → phải nằm trong **dataset repo của Lô A**, không lô khác.
>
> Nếu câu trả lời là *"Lô A"* mà file lại nằm ở code repo → **đó chính là "lưu riêng biệt"**.

### 5.5. Quy tắc commit

| Khi nào | Commit gì | Ở đâu | Tag |
|---|---|---|---|
| S1 xong | `eval/`, `test/`, `gold/`, `split_val.csv` | **dataset repo của lô** | — |
| S5 xong (vòng N) | `runs/rN/`, `releases/vN/` | **dataset repo của lô** | `vN-data` |
| Train xong | `models/vN/` (metadata + con trỏ weights) | **dataset repo của lô** | `vN-model` |
| Tổng hợp | `metrics/`, `registry/` | **code repo** | — |

```bash
git -C ml-data/lot_001 checkout v1-data   # thấy đúng trạng thái dữ liệu vòng 1 của lô 001
```

### 5.6. Quy tắc commit — 3 câu hỏi

Trước khi commit 1 file, trả lời:
1. **Nó thuộc về lô nào?** → của riêng lô nào thì sang dataset repo của lô đó.
2. **Kết quả của 1 vòng hay của cả hệ thống?** → 1 vòng (checkpoint, prelabel, log vòng) → object store + con trỏ.
3. **Có tạo lại được không?** → tạo lại được → không commit. Không tạo lại được (nhãn, manifest, split, gold, QC log) → commit.

**Riêng checkpoint model qua các vòng:** metadata nằm trong `lot_001/models/v1/` ·
weights nằm ở object store · dòng chỉ mục nằm ở `model_registry/registry.yaml`.
→ **Weights là thứ duy nhất được chia sẻ qua lô** (lô sau mượn để prelabel).
**Metadata và số đo thì tuyệt đối không chia sẻ** — chúng chỉ có nghĩa khi đi cùng bộ đo của lô đó.

---

## PHẦN 6: LUÂN CHUYỂN GIỮA CÁC PHIÊN & CHU TRÌNH

### 6.1. `lot_001/state.json` — bộ nhớ CỦA LÔ NÀY

> `state.json` là **trạng thái của 1 lô** ⇒ nằm trong **dataset repo của lô đó**, không ở code repo.
> (Code repo phải stateless — nếu không, 2 lô chạy song song sẽ đè trạng thái lên nhau.)

```json
{
  "current_round": 2,
  "pool_remaining": 54500,
  "released": ["r1"],
  "trained_models": {
    "v0": {"release": null,  "note": "COCO pretrained, baseline"},
    "v1": {"release": "r1", "checkpoint": "lot_001/models/v1"}
  },
  "next_release": "r2",
  "next_selection": "lot_001/runs/r2/picks.csv",
  "gold_set": {"n": 200, "errors": 0, "ci95_upper": 0.015,
               "threshold": 0.02, "verdict": "PASS"},
  "blocked_by": null
}
```

**Nguyên tắc:** không script nào hardcode "vòng 2". Mọi script đọc `state.json` **của lô đang chạy** (qua `config.yaml` → `datasets.lock.json`).
→ Hòa mở CVAT hôm sau thấy đúng 250 ảnh cần gán.
→ `blocked_by = "gold_set:r2"` ⇒ pipeline **dừng**, không sang vòng 3. **Cổng chặn được mã hoá**, không phải quy ước miệng.

### 6.2. Bảng ai viết gì, ai đọc gì

| File | Ai viết | Ai đọc | Lúc nào |
|---|---|---|---|
| `lot_001/releases/v1/split_val.csv` | N1 | tất cả | trước khi bắt đầu |
| `lot_001/exclude.json` | N1 | N1, N5 | trước khi bắt đầu |
| `splits/round1_sample.csv` | N1 | N2, N3 | đầu vòng 1 |
| `lot_001/runs/r1/prelabel_ref.yaml` | N2 | N3 | đầu vòng 1 |
| `logs/annot_time.csv` | N3 | N4, metrics | trong lúc gán |
| `exports/labels/*.txt` | N3 | N4 | sau khi gán |
| `releases/r1/labels/` | N4 (QC pass) | N3 (train) | cuối vòng 1 |
| `releases/r1/manifest.csv` | N4 | N5 | cuối vòng 1 |
| `releases/r1/provenance.csv` | N4 | N5, metrics | cuối vòng 1 |
| `lot_001/models/v1/` | N3 | N2, N5 | sau train v1 |
| `rankings/round2_hardcase.csv` | N5 | N2, N3 | đầu vòng 2 |
| `metrics/eval_results.csv` | N3 | N5, báo cáo | sau mỗi train |

**Không thông tin nào nằm ở 2 chỗ.** Đó là điều làm hệ thống chặt thay vì lợ lợ.

### 6.3. 1 ảnh đi qua 2 vòng

```
bdd_00001.jpg  (nằm 1 chỗ: lot_001/incoming/images/ — không copy)
  S1  splits/round1_sample.csv       "chọn vòng 1, class=car, quota 12%"
  S2  lot_001/runs/r1/prelabel_ref.yaml          box đoán, conf 0.31
  S3  CVAT gán tay 42.3s → exports/labels/bdd_00001.txt
      logs/annot_time.csv: bdd_00001, N1, no_prelabel, 42.3
  S4  qc_report.csv: b1, 0 lỗi rule, PASS
      gold_result.csv: b1, 1/48 gold sai = 2.1% → FAIL → rework → PASS
  S5  releases/r1/labels/bdd_00001.txt
      releases/r1/manifest.csv: N1, N4, 42.3s, 7 box, v0, PASS
      lot_001/models/v1/  (train trên r1)
      metrics/eval_results.csv: v0 mAP .581 → v1 mAP .618
  ─────────────────────────────────────────────
bdd_00777.jpg  (ẢNH MỚI, vòng 2)
  S6  rankings/scores_top.csv   unc .72, disagree .81, freq_inv .33
      picked.txt: score 0.74, reason "disagreement 2 model"
      splits/round2_hardcase.csv
  S2  prelabel bằng v1
  S3  sửa prelabel 21.7s → exports/labels/bdd_00777.txt
  S4  QC pass
  S5  releases/r2/{labels,provenance.csv,manifest.csv}
      lot_001/models/v2/  (train trên r1 + r2)
```

**Không ảnh nào bị copy.** Mỗi vòng chỉ **sinh thêm file text**.

### 6.4. Ảnh đi qua 3 nơi, copy đúng 2 lần

```
raw/bdd100k/images/  ──copy──▶  pool/images/  ──copy──▶  CVAT
      (bất biến)          (làm việc)              (bắt buộc: CVAT cần ảnh trong task)
                                              │
                                              └─export─▶ releases/rN/labels/ (chỉ nhãn)
```

**Không bao giờ copy ảnh từ release này sang release khác.** Ảnh giữ nguyên 1 bản; chỉ nhãn biến động.

---

## PHẦN 7: CHỨNG MINH "CHI PHÍ RẺ"

### 7.1. Vòng 0 — điều kiện tiên quyết

> **Vòng 1 dùng v0 (COCO) để prelabel toàn bộ pool.** Nhờ vậy **vòng 1 cũng có prelabel** → chỉ số tiết kiệm thời gian đo được **ngay từ vòng 1**.

Nếu không có Vòng 0: vòng 1 gán tay thuần → không có prelabel → **không đo được time saved ở vòng 1** → 50% dữ liệu không dùng để chứng minh chi phí rẻ.

Vòng 0 chỉ cần **1 lần inference** trên 60k ảnh (vài giờ GPU) — rẻ hơn nhiều so với mất 50% bằng chứng.

### 7.2. Cách đo — phải paired

```
Cùng 1 ảnh, cùng 1 người, gán 2 lần:
  (a) không prelabel  → bắt giờ từng frame
  (b) có prelabel    → bắt giờ từng frame

time_saved% = (mean_a − mean_b) / mean_a
```
Đồng thời đếm **số box phải sửa**: `n_boxes_prelabel` vs `n_boxes_final`.

> **Điều kiện:** file log phải có 2 cột `annotator` + `condition`. Thiếu 2 cột này → con số vô nghĩa (đó là lỗi của slide nhóm khác: đo 10 người trên 10 ảnh khác nhau).

### 7.3. Chứng minh bằng đường cong, không bằng 1 số

| | Vòng 0 | Vòng 1 | Vòng 2 |
|---|---|---|---|
| Model prelabel | v0 (COCO) | v1 | v2 |
| Giây/frame (dự kiến) | — | ~28s | ~20s |
| Box phải sửa/frame | — | ~2 | ~1 |
| So với baseline 45s | — | **−38%** | **−56%** |

### 7.4. Ngoại suy lên 20k

```
Baseline : 20 000 × 45s = 250 giờ
M50      : 20 000 × 22s ≈ 122 giờ
→ tiết kiệm ≈ 128 giờ ≈ 16 người-ngày
```
**Đây là con số giám khảo quan tâm** — và nó chỉ đúng nếu Vòng 0 tồn tại.

---

## PHẦN 8: CHỨNG MINH "CHẤT LƯỢNG KHÔNG TỤT"

### 8.1. 2 tầng bằng chứng trên tập gán

| Tầng | Cơ chế | Phủ | Bắt được lỗi gì |
|---|---|---|---|
| **T1** | Rule-based + **check box THIẾU bằng disagreement 2 model** | **100% box** | lỗi hình thức, vật thể bị bỏ sót |
| **T2** | **Gold set 200 ảnh có GT thật**, giấu khỏi người gán, trộn vào mọi lô | thống kê, đủ mẫu | sai class, sai vị trí, **lỗi do prelabel sai mà người duyệt mặc định** |

**Tại sao T2 mới là bằng chứng thật:** rule-based chỉ bắt lỗi hình thức, không bắt "gán sai nghĩa". Chỉ gold set mới có **đáp án đúng** để so.

### 8.2. Sửa lỗi "5% gold set không đủ"

Quy tắc 3 (95% upper bound khi 0 lỗi): `upper ≈ 3/n`

| Số ảnh gold | 0 lỗi → lỗi thực ≤ | 1 lỗi → lỗi thực ≤ |
|---|---|---|
| **25** (5% của 500) | **12%** ❌ | 14% |
| 100 | 3% ❌ | 4% |
| **200** | **1.5%** ✅ | 2.5% |
| 400 | 0.75% | 1.4% |

Ngưỡng đề tài là **≤ 2%**. 25 ảnh → không đạt và **không thể** đạt.

**→ Chốt: gold set cố định 200 ảnh.**
- Lấy từ `labeled/` (chỉ nơi có GT sẵn — ảnh từ `unlabeled/` không có GT)
- Cân bằng class theo phân phối lô đang gán (nếu không, gold toàn ảnh dễ → lỗi ở class hiếm không bị đo)
- **Loại khỏi release** (không vào train) → đo được lỗi ở cả ảnh không prelabel (v1) lẫn có prelabel (v2+)
- Trộn 10–20% vào mỗi lô (đủ số mẫu mỗi lô)

### 8.3. Cam kết trung thực, không tuyên bố tuyệt đối

> "Trong 4890 box của release r2, với 95% tin cậy, **sai không quá 24 box**."

Không ai chứng minh được "0 lỗi" bằng lấy mẫu. Nhưng "≤ 24 lỗi / 4890 box, CI 95%" là một tuyên bố **khoa học, kiểm chứng được**.

### 8.4. Bảng chứng minh — sinh tự động

```csv
release,n_images,n_boxes,rule_checked,rule_errors,rule_pass_rate,
gold_n,gold_errors,gold_error_rate,ci95_upper,threshold,verdict,
boxes_human_drawn,boxes_prelabel_accepted,boxes_prelabel_edited,prelabel_accept_rate,
expected_errors_total
r1,500,3142,3142,0,100%,200,1,0.50%,2.5%,2.0%,PASS,3142,0,0,-,16
r2,750,4890,4890,0,100%,200,0,0.00%,1.5%,2.0%,PASS,210,3210,1470,68.6%,24
```

### 8.5. Bảng "ai bắt được lỗi nào"

| Loại lỗi | Rule (100% box) | Gold set | Ai phát hiện |
|---|---|---|---|
| Box ngoài ảnh, quá nhỏ, trùng | ✅ | | QC |
| Box **thiếu** (model bỏ sót) | ✅ (disagreement 2 model) | | QC |
| Sai class (person ↔ rider) | ❌ | ✅ | Gold |
| Box sai vị trí | ❌ | ✅ | Gold |
| **Model đoán sai, người duyệt mặc định** | ❌ | ✅ | Gold |
| Người gán cẩu thả | ❌ | ✅ | Gold + agreement |

### 8.6. Đồng thời — chất lượng *model* không tụt

`metrics/eval_results.csv`: mAP v0 → v1 → v2 trên **cùng** 150 ảnh đóng băng.

---

## PHẦN 9: CHỨNG MINH "VÒNG LẶP CÓ ÍCH"

### 9.1. Vì sao "mAP tăng" KHÔNG chứng minh được quality gain

mAP v1 > mAP v0 có thể chỉ vì **có thêm 500 ảnh**, không phải vì **chọn đúng ảnh**.

→ Phải so 2 nhánh **cùng budget K**:

```
A) gán K=250 ảnh NGẪU NHIÊN từ pool → train → mAP_A
B) gán K=250 ảnh HARD CASE   từ pool → train → mAP_B
ΔmAP = B − A   ← đây mới là "quality gain"
```

**Nếu ΔmAP ≤ 0 → M50 không có giá trị.** Số này bắt buộc phải có trong báo cáo.

### 9.2. Công thức chọn hard case — 3 tín hiệu

```
score = w1·uncertainty + w2·disagreement(2 model) + w3·class_freq_inverse
```
+ Lọc trước: đã gán / near-dup / ảnh rỗng
+ Quota: top-K theo class → class hiếm (`train`, `rider`) không bị bỏ sót

**Chỉ dùng uncertainty → chọn ảnh model *lưỡng lự nhưng đúng* → không sửa được lỗi.**
`disagreement` là tín hiệu mạnh nhất: bắt được "model tự tin nhưng sai" (confidence 0.92, sai hoàn toàn).

### 9.3. Hai đường cong đi cùng chiều = bằng chứng cuối

```
mAP:      v0 0.581 → v1 0.618 → v2 0.634      (tăng)
s/frame:  45s  → 28s  → 20s                  (giảm)
ΔmAP:     hard case − random = +2.1pt         (vòng lặp có ích)
```

---

## PHẦN 10: ĐIỀU TRA KHI CÓ VẤN ĐỀ

Tra cứu 1 ảnh (`bdd_00777.jpg`), 5 bước — mỗi bước là 1 file cụ thể:

```
1. ảnh này ở đâu, GT ở đâu?
   → lot_001/lot.yaml
   → lot_001/releases/v1/split_val.csv
   → lot_001/eval/eval_manifest.csv  (nếu là ảnh eval)

2. ai gán, ai duyệt, vòng nào, QC ra sao?
   → lot_001/releases/r2/manifest.csv

3. nhãn thô vs nhãn sau QC khác nhau ở đâu?
   → lot_001/runs/r1/labels_raw/bdd_00777.txt   (thô)
   → lot_001/releases/r2/labels/bdd_00777.txt        (sau QC)

4. lô đó có lỗi gì?
   → lot_001/logs/qc_report.csv
   → lot_001/logs/gold_result.csv
   → lot_001/logs/agreement.json
   → lot_001/logs/annot_time.csv

5. box nào do model sinh ra?
   → lot_001/releases/r2/provenance.csv

6. giữa vòng 1 và vòng 2, ảnh này có bị đổi nhãn không?
   → git -C ml-data/lot_001 diff v1-data v2-data -- releases/
```

**Git là nhật ký không thể sửa.** Mỗi release = 1 commit + 1 tag trong **dataset repo của lô** → "lúc đó dữ liệu trông thế nào" trả lời bằng `git -C ml-data/lot_001 checkout v1-data`.

---

## PHẦN 11: BẢNG TỔNG HỢP — FILE NÀO CHỨNG MINH ĐIỀU GÌ

| Cần chứng minh | File sinh ra | Dòng/số cụ thể |
|---|---|---|
| **Chi phí giảm** | `lot_001/logs/annot_time.csv` → `metrics/annot_time_summary.csv` | `time_saved%` = 38%/56%; `n_boxes_prelabel` vs `n_boxes_final` |
| **Ngoại suy 20k** | `metrics/annot_time_summary.csv` + `config.yaml` | 128 giờ ≈ 16 người-ngày |
| **Nhãn đúng — hình thức** | `lot_001/logs/qc_report.csv` | `rule_checked = n_boxes` (100%), `rule_errors = 0` |
| **Nhãn đúng — ngữ nghĩa** | `lot_001/logs/gold_result.csv` → `metrics/label_quality.csv` | `ci95_upper ≤ 0.02` |
| **Lỗi do prelabel lọt** | `lot_001/logs/box_provenance_audit.csv` | box sai ở ảnh gold + `origin` của box đó |
| **Model không tụt** | `metrics/eval_results.csv` | v0 .581 → v1 .618 → v2 .634 trên cùng 150 ảnh |
| **Vòng lặp có ích** | `metrics/hardcase_yield.csv` | ΔmAP = +2.1pt (cùng K=250) |
| **Không rò rỉ** | `lot_001/exclude.json` + `registry/exclude_global.json` + `tests/test_no_leakage.py` | `eval ∩ pool = ∅` |
| **Tái lập** | tag `v1-data` (dataset repo lô) + `lot_001/models/vN/train_meta.yaml` + `config.yaml` | `git -C ml-data/lot_001 checkout v1-data` |
| **Điều tra** | `lot_001/releases/vN/manifest.csv` + `provenance.csv` | ai gán, ai review, vòng nào, box nào của model |

---

## PHẦN 12: 5 PHẢN BIỆN CÓ THỂ XẢY RA

| Phản biện | Trả lời | Dựa vào |
|---|---|---|
| *"Vòng 1 chưa có model M50, lấy gì mà prelabel?"* | **Vòng 0**: prelabel toàn bộ pool bằng v0 (COCO) — 1 lần inference, vài giờ GPU. Không có Vòng 0 thì 50% dữ liệu không chứng minh được chi phí rẻ. | `stages/s0_prelabel_all.py` |
| *"Prelabel sai mà người duyệt mặc định thì sao?"* | Đó là lý do cần **provenance/box** + **gold set 200 ảnh**. Gold set là tầng **duy nhất** phát hiện loại lỗi này. | `provenance.csv`, `box_provenance_audit.csv` |
| *"5% gold set là đủ rồi"* | 5% của 500 = 25 ảnh → chỉ chứng minh được lỗi **≤ 12%**, không đạt ngưỡng 2%. Cần **200 ảnh** → **≤ 1.5%**. | Quy tắc 3, CI 95% |
| *"mAP tăng là do thêm ảnh chứ không phải do chọn đúng ảnh"* | Đúng → phải có **2 nhánh cùng budget K**. Chỉ **ΔmAP** mới là quality gain. | `metrics/hardcase_yield.csv` |
| *"Ai biết mAP tăng là do rò rỉ?"* | Eval 150 ảnh **đóng băng** từ đầu, `exclude.json` liệt kê, `test_no_leakage.py` assert, và eval **không** dùng làm điều kiện dừng. | `exclude.json`, `tests/` |

---

## PHẦN 13: 3 THỨ KHÔNG THỂ BỎ

Bỏ 3 thứ này thì kết quả **không đáng tin**:

| | Không có thì |
|---|---|
| **`lot_001/gold/labels/` (200 ảnh)** | Không chứng minh được nhãn đúng. 5% lô = 25 ảnh → chỉ chứng minh được lỗi ≤ 12% |
| **`provenance.csv`** | Không biết box nào do model sinh → không đo được prelabel có đáng tin, không truy vết được lỗi |
| **`exclude.json` + `test_no_leakage.py`** | Không chặn được ảnh eval lọt vào pool → mAP tăng giả → mất trắng toàn bộ |

---

## PHẦN 14: ĐỐI CHIẾU VỚI YÊU CẦU ĐỀ BÀI

| Yêu cầu đề bài | Cấu trúc này có gì |
|---|---|
| **Demo end-to-end** | `pipeline/run_pipeline.py` + `stages/` + `dashboard/` + `reports/slides/` |
| **dataset versioned** | `lot_001/releases/vN/` + git tag `vN-data` (trong dataset repo của lô) + `split_val.csv` đóng băng |
| **model before/after** | `lot_001/models/v0,v1,v2` + `metrics/eval_results.csv` |
| **Quality gain** | `metrics/hardcase_yield.csv` (2 nhánh cùng budget K) |
| **annotation time saved** | `lot_001/logs/annot_time.csv` → `metrics/annot_time_summary.csv` (paired) |
| **reproducibility** | `config.yaml` + `datasets.lock.json` + seed 42 + manifest + tag + `train_meta.yaml` |

---

## PHẦN 15: KIỂM TRA THỰC TẾ — LỖI "LƯU RIÊNG BIỆT" TRONG GIT

Học thuyết "mọi lô ảnh đều dùng 1 bộ code" chỉ được chứng minh bằng cách **quét repo thật**.

### 15.1. Kết quả quét

| Artifact | Phát hiện | Đích đúng |
|---|---|---|
| `models/final.pt` (ActiveLearningPipeline) | ⚠️ `.gitignore` ghi `*.pt` nhưng lại có `!models/final.pt` — **cố tình giữ 1 weights trong git** | Object store + `weights_ref.yaml` (uri + sha256) |
| `results/round{0,1,2}/model.pt` | ✅ Đã gitignore | Thêm con trỏ + hash |
| `results/round{0,1,2}/metrics.json` | ✅ Commit — nhỏ, cần cho báo cáo | Giữ nguyên |
| `results/*/preview.jpg` (≈1.5 MB) | ⚠️ Ảnh sinh ra, không cần trong git | `.gitignore` |
| `out/label/*.html` | ✅ Đã gitignore | Giữ nguyên |
| `*.mp4` (K5-L2-DAY20) | ✅ Đã gitignore | Giữ nguyên |
| `submission/prelabel/*_model.xml` | ✅ XML prelabel là **bằng chứng** → phải commit | Giữ nguyên |
| **`versions/{v0,v1,v2}/` ở gốc code repo (M50)** | ❌ **Lỗi nguy hiểm nhất** — checkpoint của các lô sẽ đè lên nhau, mAP đo trên eval của lô nào? | **`lot_001/models/vN/`** trong dataset repo của lô |

### 15.2. Cách sửa cho lỗi `versions/` ở gốc code repo

```
① XÓA versions/ ở gốc code repo
② Tạo lot_001/models/v0|v1|v2/ trong dataset repo của Lô A
③ Mỗi metrics.json kèm eval_ref: eval/  → biết chính xác đo trên eval của lô nào
④ Code repo chỉ giữ model_registry/registry.yaml làm DÒNG CHỈ MỤC (1 dòng / model / lô)
```

### 15.3. Mẫu `.gitignore` cho code repo chạy nhiều lô

```
*.pt  *.pth  *.onnx  *.safetensors  *.engine
*.jpg  *.mp4
prelabel/*/          results/*/preview.jpg
versions/            ml-data/            data/*
```

**Không có dòng `!` đảo ngược** cho bất kỳ file nhị phân nào.

---

## PHẦN 16: TÓM TẮT

| Câu hỏi | Trả lời |
|---|---|
| **Bài toán** | Gán nhãn ảnh có vòng lặp: rẻ hơn, chất lượng không tụt |
| **Chi phí rẻ — chứng minh bằng gì** | `lot_001/logs/annot_time.csv` (paired) → `metrics/annot_time_summary.csv`; cần **Vòng 0** |
| **Chất lượng nhãn — chứng minh bằng gì** | Rule 100% box + gold 200 ảnh (CI 95%) + provenance/box → `metrics/label_quality.csv` |
| **Vòng lặp có ích — chứng minh bằng gì** | `metrics/eval_results.csv` + `metrics/hardcase_yield.csv` |
| **Version lưu gì** | **Nhãn + manifest + provenance**, không lưu ảnh. 2 lớp: `lot_001/releases/vN` (truy vết) + `lot_001/snapshots/vN` (tái lập) |
| **Luân chuyển** | Mỗi vòng = 1 commit + 1 tag **trong dataset repo của lô** |
| **Tổ chức dữ liệu** | **1 lô = 1 dataset repo** (`eval/ test/ gold/ pool/ runs/ releases/ models/`). Eval/test/gold **riêng theo lô** — không dùng chung giữa các lô |
| **Tổ chức code** | **1 code repo** stateless cho N lô. Thêm lô = thêm dataset repo + 1 entry config, **không sửa code** |
| **Điều tra** | `manifest.csv` (ai gán/review) + `provenance.csv` (box nào của model) + git diff giữa các tag |
