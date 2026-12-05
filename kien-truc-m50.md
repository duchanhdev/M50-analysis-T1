# M50 — Lý thuyết cấu trúc & quản lý

> Tài liệu này là **nền tảng thiết kế** cho đề tài M50 (End-to-End Human-in-the-Loop Annotation Lab).
> Mọi thứ trong repo phải trả lời được 1 trong 3 câu hỏi ở Phần 1. Không có ngoại lệ.

---

## PHẦN 0: MỐC CHU TRÌNH

```
 ┌────────────────────────────────────────────────────────────┐
   │                    CHU TRÌNH M50                          │
   └────────────────────────────────────────────────────────────┘
      │
      ▼
 [S0] INGEST ────────────────────────────────────────────────┐
   │  BDD100K images/ + labels/  → dataset/bdd100k/           │
   │  data_manifest.csv        → dataset/metadata/            │
   │  class_distribution.csv   → dataset/metadata/            │
   ▼                                                            │
 [S1] TÁCH EVAL + CHỌN MẪU VÒNG 1                           │
   │  150 ảnh từ test/  → dataset/eval/                      │
   │  500 ảnh từ pool/  → dataset/splits/round1_sample.csv   │
   │  split.json + exclude.json → dataset/metadata/           │
   ▼                                                            │
 [S2] PRE-LABEL bằng model v_k                                │
   │  scores.csv → 02_auto_labeling/prelabel/v_k/              │
   │  upload ảnh + box vào CVAT                                │
   ▼                                                            │
 [S3] GÁN TAY TRONG CVAT                                      │
   │  log thời gian → 03_annotation_qc/logs/annot_time.csv    │
   │  export nhãn thô → 03_annotation_qc/exports/labels/      │
   ▼                                                            │
 [S4] QC GATE  (CỔNG CHẶN)                                   │
   │  rule-based → logs/qc_report.csv                          │
   │  gold set   → logs/gold_result.csv                        │
   │  agreement  → logs/agreement.json                         │
   │  FAIL → quay lại S3 (rework) · PASS → ↓                   │
   ▼                                                            │
 [S5] RELEASE + TRAIN                                         │
   │  labels + provenance + manifest → dataset/releases/rN/   │
   │  train từ (r1 ∪ … ∪ rN)  → versions/vN/                 │
   │  đo mAP trên dataset/eval/ → metrics/                     │
   ▼                                                            │
 [S6] CHỌN HARD CASE VÒNG SAU                                 │
   │  score pool (loại ảnh đã gán + eval)                      │
   │  → 05_active_learning/rankings/                           │
   │  → dataset/splits/roundN+1_hardcase.csv                   │
   │  → pipeline/state.json                                     │
   └────────────────────────────────────────────────────────────┘
```

**S4 là cổng chặn.** Qua được mới được tạo `releases/rN/`. Đó là lý do tồn tại 2 vùng nhãn:

| Vùng | Nội dung | Ai dùng |
|---|---|---|
| `03_annotation_qc/exports/labels/` | nhãn **thô** (người vẽ ra, chưa kiểm) | N4 (QC) |
| `dataset/releases/rN/labels/` | nhãn **sau QC** (được phép train) | N3 (train), N5 (đọc) |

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
> → `dataset/metadata/`, **không** phải `01_data_preparation/metadata/`.
>
> **R2 — Sinh ra ở đâu, đọc ở đó, đó là 1 chỗ.**
> Không file nào được ghi ở 2 nơi.
> → `metrics/` tổng hợp, **không** có `04_model_training/metrics/`.
>
> **R3 — Tạo lại được → không commit. Không tạo lại được → phải commit.**
> Ảnh tải lại được → `.gitignore`. Nhãn chỉ con người làm được → **phải commit**.

**Hệ quả trực tiếp:**
- Bỏ `dataset/train_seed/` → `releases/rN/manifest.csv` đã có `source_path`, tạo thêm thư mục ảnh là copy thừa.
- Bỏ `dataset/val/` → không tune hyperparam ⇒ không cần val ⇒ không có chỗ nào bị "dùng để quyết định" ⇒ không rò rỉ.
- Bỏ `04_model_training/metrics/` → theo R2.

---

## PHẦN 3: TẬP DỮ LIỆU — 3 TẬP, KHÔNG PHẢI 4

```
BDD100K 70k ảnh
├─ labeled/    10k  ✅ CÓ GT  ──→ TRAIN (fine-tune v1, v2)
├─ test/       7k   ✅ CÓ GT  ──→ EVAL 150 ảnh (đóng băng)
└─ unlabeled/  60k  ❌ KHÔNG GT ──→ POOL (chọn mẫu + hard case)
```

| Tập | Vai trò | Có GT | Được dùng để quyết định gì? |
|---|---|---|---|
| `labeled/` | Train | ✅ | — (dùng để học) |
| `test/` | **Eval 150 ảnh** | ✅ | ❌ **KHÔNG** — chỉ báo cáo |
| `unlabeled/` | Pool | ❌ | ✅ Chọn mẫu, chọn hard case |

### 3.1. Không có val — và lý do

Đề bài **fix hyperparams** (model, imgsz, batch, seed). Không tune ⇒ không cần val.
Không tuning ⇒ **không có tập nào bị "dùng để quyết định"** ⇒ không có chỗ nào rò rỉ.

> **Câu phải ghi trong báo cáo:**
> *"Do cấu hình được cố định trước khi train và không thực hiện hyperparameter tuning, nhóm không tách tập validation riêng. Toàn bộ số đo mAP được đo trên tập eval cố định 150 ảnh, chỉ dùng để báo cáo, không dùng để ra quyết định nào."*

### 3.2. Hệ quả bắt buộc: stopping criteria

```
Dừng vòng lặp khi:  chi phí/frame tăng lại (hiệu suất giảm)
              HOẶC:  hard-case yield không còn cao
              HOẶC:  hết ngân sách gán
   ❌ KHÔNG dùng:  mAP eval đạt ngưỡng   ← làm eval mất trung lập
```

### 3.3. 150 ảnh eval lấy từ đâu

**Chốt: `test/` của BDD100K, seed = 42.**

| | `test/` | `labeled/` |
|---|---|---|
| Có GT? | ✅ | ✅ |
| Rủi ro trùng pool | **rất thấp** (không ai gán từ test) | cao |
| Kết luận | ✅ **chọn** | chỉ khi chắc chắn loại trừ |

**Quy trình (N1, làm sớm nhất — mọi người khác phụ thuộc):**
```
1. Tải BDD100K split test (7k, ~1GB)
2. random.sample(150, seed=42) → eval_ids
3. Copy 150 ảnh + labels (GT) → dataset/eval/{images,labels}/
4. Ghi split.json: eval_ids = [...150...]
5. Ghi exclude.json: eval_ids + test_ids + gold_ids
6. Test tự động: assert eval_ids ∩ pool_ids == ∅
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

| | **Lớp 1: `releases/rN/`** | **Lớp 2: `snapshots/vN/`** |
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
03_annotation_qc/exports/labels/bdd_00001.txt,dataset/releases/r1/labels/bdd_00001.txt,2026-12-08T09:12:00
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

## PHẦN 5: CẤU TRÚC GIT

### 5.1. 2 lớp vật lý

```
┌─────────────────────────────────────────────┐
│  GitHub: HITL-Active-Learning-Lab/          │
│  code + file text (manifest, nhãn, CSV)     │
└─────────────────────────────────────────────┘
                     ↕ đường dẫn trong config.yaml
┌─────────────────────────────────────────────┐
│  Server: /data/M50/                         │
│  ảnh (40GB+) — không lên git                 │
└─────────────────────────────────────────────┘
```

### 5.2. Cây repo đầy đủ

```
HITL-Active-Learning-Lab/
├── README.md                    ← cửa: bài toán + bảng kết quả + lệnh chạy
├── config.yaml                  ← 1 nguồn tham số cho toàn hệ
├── Makefile                     ← make setup / make demo / make test
├── requirements.txt
├── .gitignore
│
├── dataset/                                       ← ══ DỮ LIỆU ══
│   ├── bdd100k/                                    [S0]
│   │   ├── images/          70k ảnh gốc           .gitignore
│   │   └── labels/          GT gốc (10k ảnh)       .gitignore
│   ├── pool/                                       [S0]
│   │   └── images/          60k ảnh chưa gán       .gitignore
│   ├── eval/                                       [S1] 150 ảnh đánh giá
│   │   ├── images/                                 .gitignore
│   │   ├── labels/          GT 150 ảnh             ✅ commit
│   │   └── eval_manifest.csv  150 id, nguồn, seed  ✅ commit
│   ├── gold/                                       [S4] 200 ảnh có GT thật
│   │   ├── images/          giấu khỏi người gán    .gitignore
│   │   ├── labels/          = đáp án để kiểm chứng ✅ commit
│   │   └── gold_manifest.csv id, class mix, excluded_from_release ✅
│   ├── splits/                                     [S1][S6]
│   │   ├── round1_sample.csv   ảnh chọn vòng 1     ✅ commit
│   │   └── round2_hardcase.csv ảnh chọn vòng 2 + lý do ✅ commit
│   ├── releases/                                   [S5] ★ VERSION NỘI DUNG
│   │   ├── r1/
│   │   │   ├── labels/*.txt        nhãn sau QC      ✅ commit
│   │   │   ├── provenance.csv      1 dòng / BOX     ✅ commit
│   │   │   ├── manifest.csv        1 dòng / ẢNH    ✅ commit
│   │   │   └── RELEASE_NOTES.md                     ✅ commit
│   │   └── r2/ { ... }
│   └── metadata/                                  [S0][S1]
│       ├── data_manifest.csv    id → path, has_gt, source_split ✅
│       ├── split.json           id → eval/pool/gold  ✅ ĐÓNG BĂNG
│       ├── exclude.json         id KHÔNG được gán   ✅ CHỐT RÒ RỈ
│       └── class_distribution.csv gốc + theo vòng    ✅
│
├── 01_data_preparation/scripts/                   [S1]
│   ├── download_bdd.py · make_eval_set.py · chon_mau.py · dedup.py
├── 02_auto_labeling/                              [S2]
│   ├── scripts/{prelabel.py, backbones.py}
│   ├── configs/{yolo11n.yaml, rtdetr_r18.yaml}
│   ├── guideline/annotation_guideline.md      ← 1 trang cho người gán
│   ├── cvat_labels.json
│   ├── prelabel/{v0,v1}/scores.csv             .gitignore (tạo lại được)
│   └── report.md
├── 03_annotation_qc/                              [S3][S4] ★ CHI PHÍ + ★ CHẤT LƯỢNG
│   ├── scripts/{export_cvat.py, qc.py, gold_set.py, gold_check.py, agreement.py}
│   ├── exports/labels/*.txt       nhãn thô ra CVAT ✅
│   └── logs/
│       ├── annot_time.csv         ⭐ id, annotator, condition, seconds, n_box
│       ├── qc_report.csv          ⭐ lô, lỗi rule, verdict
│       ├── gold_result.csv         ⭐ ảnh gold, lỗi, origin box lỗi
│       ├── box_provenance_audit.csv ⭐ box sai ở ảnh gold + origin
│       └── agreement.json          kappa giữa 2 người
├── 04_model_training/scripts/                     [S5]
│   ├── train.py · evaluate.py · compare_branches.py
│   └── configs/{train_v1.yaml, train_v2.yaml}
├── 05_active_learning/scripts/                    [S6] ★ GIÁ TRỊ VÒNG LẶP
│   ├── score.py · disagreement.py · rank.py · pick_hardcase.py
│   ├── configs/scoring.yaml
│   └── rankings/{scores_top.csv, picked.txt}
│
├── pipeline/
│   ├── run_pipeline.py
│   ├── stages/{s0,s1,s2,s3,s4,s5,s6}.py
│   └── state.json                   ← bộ nhớ chu trình
├── versions/{v0,v1,v2}/            checkpoint + train_meta.yaml + metrics.json
├── metrics/                        ← ★ TỔNG HỢP (báo cáo kéo từ đây)
│   ├── summary.json
│   ├── annot_time_summary.csv      ⭐ time_saved %, cost/frame, ngoại suy 20k
│   ├── label_quality.csv           ⭐ rule 100%, gold err, CI95, verdict
│   ├── eval_results.csv            ⭐ mAP v0/v1/v2 trên 150 ảnh
│   └── hardcase_yield.csv          ⭐ ΔmAP hard case vs random
├── tests/{test_no_leakage.py, test_qc.py, test_dedup.py}
├── dashboard/index.html
└── reports/{final_report.md, slides/index.html}
```

### 5.3. Quy tắc commit

| Khi nào | Commit gì | Tag |
|---|---|---|
| S1 xong | `dataset/metadata/`, `dataset/eval/`, `dataset/splits/round1_sample.csv` | — |
| S5 xong (vòng N) | `dataset/releases/rN/` + `metrics/` | `rN-data` |
| Train xong | `versions/vN/` | `vN-model` |

```bash
git checkout r1-data     # thấy đúng trạng thái dữ liệu vòng 1
```

---

## PHẦN 6: LUÂN CHUYỂN GIỮA CÁC PHIÊN & CHU TRÌNH

### 6.1. `pipeline/state.json` — bộ nhớ

```json
{
  "current_round": 2,
  "pool_remaining": 54500,
  "released": ["r1"],
  "trained_models": {
    "v0": {"release": null,  "note": "COCO pretrained, baseline"},
    "v1": {"release": "r1", "checkpoint": "versions/v1"}
  },
  "next_release": "r2",
  "next_selection": "dataset/splits/round2_hardcase.csv",
  "gold_set": {"n": 200, "errors": 0, "ci95_upper": 0.015,
               "threshold": 0.02, "verdict": "PASS"},
  "blocked_by": null
}
```

**Nguyên tắc:** không script nào hardcode "vòng 2". Mọi script đọc `state.json`.
→ Hòa mở CVAT hôm sau thấy đúng 250 ảnh cần gán.
→ `blocked_by = "gold_set:r2"` ⇒ pipeline **dừng**, không sang vòng 3. **Cổng chặn được mã hoá**, không phải quy ước miệng.

### 6.2. Bảng ai viết gì, ai đọc gì

| File | Ai viết | Ai đọc | Lúc nào |
|---|---|---|---|
| `dataset/metadata/split.json` | N1 | tất cả | trước khi bắt đầu |
| `dataset/metadata/exclude.json` | N1 | N1, N5 | trước khi bắt đầu |
| `splits/round1_sample.csv` | N1 | N2, N3 | đầu vòng 1 |
| `prelabel/v0/scores.csv` | N2 | N3 | đầu vòng 1 |
| `logs/annot_time.csv` | N3 | N4, metrics | trong lúc gán |
| `exports/labels/*.txt` | N3 | N4 | sau khi gán |
| `releases/r1/labels/` | N4 (QC pass) | N3 (train) | cuối vòng 1 |
| `releases/r1/manifest.csv` | N4 | N5 | cuối vòng 1 |
| `releases/r1/provenance.csv` | N4 | N5, metrics | cuối vòng 1 |
| `versions/v1/` | N3 | N2, N5 | sau train v1 |
| `rankings/round2_hardcase.csv` | N5 | N2, N3 | đầu vòng 2 |
| `metrics/eval_results.csv` | N3 | N5, báo cáo | sau mỗi train |

**Không thông tin nào nằm ở 2 chỗ.** Đó là điều làm hệ thống chặt thay vì lợ lợ.

### 6.3. 1 ảnh đi qua 2 vòng

```
bdd_00001.jpg  (nằm 1 chỗ: dataset/bdd100k/images/ — không copy)
  S1  splits/round1_sample.csv       "chọn vòng 1, class=car, quota 12%"
  S2  prelabel/v0/scores.csv          box đoán, conf 0.31
  S3  CVAT gán tay 42.3s → exports/labels/bdd_00001.txt
      logs/annot_time.csv: bdd_00001, N1, no_prelabel, 42.3
  S4  qc_report.csv: b1, 0 lỗi rule, PASS
      gold_result.csv: b1, 1/48 gold sai = 2.1% → FAIL → rework → PASS
  S5  releases/r1/labels/bdd_00001.txt
      releases/r1/manifest.csv: N1, N4, 42.3s, 7 box, v0, PASS
      versions/v1/  (train trên r1)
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
      versions/v2/  (train trên r1 + r2)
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
   → dataset/metadata/data_manifest.csv
   → dataset/metadata/split.json
   → dataset/eval/eval_manifest.csv  (nếu là ảnh eval)

2. ai gán, ai duyệt, vòng nào, QC ra sao?
   → dataset/releases/r2/manifest.csv

3. nhãn thô vs nhãn sau QC khác nhau ở đâu?
   → 03_annotation_qc/exports/labels/bdd_00777.txt   (thô)
   → dataset/releases/r2/labels/bdd_00777.txt        (sau QC)

4. lô đó có lỗi gì?
   → 03_annotation_qc/logs/qc_report.csv
   → 03_annotation_qc/logs/gold_result.csv
   → 03_annotation_qc/logs/agreement.json
   → 03_annotation_qc/logs/annot_time.csv

5. box nào do model sinh ra?
   → dataset/releases/r2/provenance.csv

6. giữa vòng 1 và vòng 2, ảnh này có bị đổi nhãn không?
   → git diff r1-data r2-data -- dataset/releases/
```

**Git là nhật ký không thể sửa.** Mỗi release = 1 commit + 1 tag → "lúc đó dữ liệu trông thế nào" trả lời bằng `git checkout r1-data`.

---

## PHẦN 11: BẢNG TỔNG HỢP — FILE NÀO CHỨNG MINH ĐIỀU GÌ

| Cần chứng minh | File sinh ra | Dòng/số cụ thể |
|---|---|---|
| **Chi phí giảm** | `logs/annot_time.csv` → `metrics/annot_time_summary.csv` | `time_saved%` = 38%/56%; `n_boxes_prelabel` vs `n_boxes_final` |
| **Ngoại suy 20k** | `metrics/annot_time_summary.csv` + `config.yaml` | 128 giờ ≈ 16 người-ngày |
| **Nhãn đúng — hình thức** | `logs/qc_report.csv` | `rule_checked = n_boxes` (100%), `rule_errors = 0` |
| **Nhãn đúng — ngữ nghĩa** | `logs/gold_result.csv` → `metrics/label_quality.csv` | `ci95_upper ≤ 0.02` |
| **Lỗi do prelabel lọt** | `logs/box_provenance_audit.csv` | box sai ở ảnh gold + `origin` của box đó |
| **Model không tụt** | `metrics/eval_results.csv` | v0 .581 → v1 .618 → v2 .634 trên cùng 150 ảnh |
| **Vòng lặp có ích** | `metrics/hardcase_yield.csv` | ΔmAP = +2.1pt (cùng K=250) |
| **Không rò rỉ** | `dataset/metadata/exclude.json` + `tests/test_no_leakage.py` | `eval ∩ pool = ∅` |
| **Tái lập** | tag `r1-data` + `versions/vN/train_meta.yaml` + `config.yaml` | `git checkout r1-data` |
| **Điều tra** | `releases/rN/manifest.csv` + `provenance.csv` | ai gán, ai review, vòng nào, box nào của model |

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
| **`dataset/gold/labels/` (200 ảnh)** | Không chứng minh được nhãn đúng. 5% lô = 25 ảnh → chỉ chứng minh được lỗi ≤ 12% |
| **`provenance.csv`** | Không biết box nào do model sinh → không đo được prelabel có đáng tin, không truy vết được lỗi |
| **`exclude.json` + `test_no_leakage.py`** | Không chặn được ảnh eval lọt vào pool → mAP tăng giả → mất trắng toàn bộ |

---

## PHẦN 14: ĐỐI CHIẾU VỚI YÊU CẦU ĐỀ BÀI

| Yêu cầu đề bài | Cấu trúc này có gì |
|---|---|
| **Demo end-to-end** | `pipeline/run_pipeline.py` + `stages/` + `dashboard/` + `reports/slides/` |
| **dataset versioned** | `dataset/releases/rN/` + git tag `rN-data` + `split.json` đóng băng |
| **model before/after** | `versions/v0,v1,v2` + `metrics/eval_results.csv` |
| **Quality gain** | `metrics/hardcase_yield.csv` (2 nhánh cùng budget K) |
| **annotation time saved** | `logs/annot_time.csv` → `metrics/annot_time_summary.csv` (paired) |
| **reproducibility** | `config.yaml` + seed 42 + manifest + tag + `train_meta.yaml` |

---

## PHẦN 15: TÓM TẮT

| Câu hỏi | Trả lời |
|---|---|
| **Bài toán** | Gán nhãn ảnh có vòng lặp: rẻ hơn, chất lượng không tụt |
| **Chi phí rẻ — chứng minh bằng gì** | `logs/annot_time.csv` (paired) → `metrics/annot_time_summary.csv`; cần **Vòng 0** |
| **Chất lượng nhãn — chứng minh bằng gì** | Rule 100% box + gold 200 ảnh (CI 95%) + provenance/box → `metrics/label_quality.csv` |
| **Vòng lặp có ích — chứng minh bằng gì** | `metrics/eval_results.csv` + `metrics/hardcase_yield.csv` |
| **Version lưu gì** | **Nhãn + manifest + provenance**, không lưu ảnh. 2 lớp: `releases/rN` (truy vết) + `snapshots/vN` (tái lập) |
| **Luân chuyển** | Mỗi vòng = 1 commit + 1 tag. `pipeline/state.json` giữ vị trí |
| **Điều tra** | `manifest.csv` (ai gán/review) + `provenance.csv` (box nào của model) + git diff giữa các tag |
