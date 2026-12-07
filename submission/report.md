# Day 21 — DMS Annotation & QC Report (`g01` / BlueTeam)

## 1. Phạm vi & Dữ liệu kiểm tra
- **Nhóm:** `g01` (`BlueTeam`, `driver_id = drv-g01`)
- **Thành viên:**
  - VI THANH ĐỨC (`2A202603051` — `26ai.ducvt2@vinuni.edu.vn`)
  - PHẠM TIẾN DŨNG (`2A202603061` — `26ai.dungpt3@vinuni.edu.vn`)
  - NGUYỄN HOÀN THIỆN (`2A202603123` — `26ai.thiennh@vinuni.edu.vn`)
  - NGUYỄN MINH HIẾU (`2A202603091` — `26ai.hieunm11@vinuni.edu.vn`)
  - DƯƠNG QUANG CHUNG (`2A202603217` — `26ai.chungdq@vinuni.edu.vn`)
- **Video clips (480 frames @ 30fps mỗi clip, tổng 1,440 frames):**
  - `g01-c1` (`synthetic_rgb`, `fatigue`)
  - `g01-c2` (`simulated_gray`, `distraction`)
  - `g01-c3` (`synthetic_rgb`, `occlusion`)
- **Landmark anchors (12 ảnh, 12 khuôn mặt, 600 điểm):**
  - 9 frame trích từ 3 video clips (`f00024`, `f00143`, `f00292`, ...) + 3 ảnh mặt thật LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`).
- **Overlap (Person #4 — `g01-c1-r2`):**
  - Gán nhãn độc lập clip `g01-c1` (480 state frames + 3 landmark anchors = 150 points).

---

## 2. So sánh Before vs After & Các lỗi đã sửa

| Chỉ số | Before (`reports/before`) | After (`reports/after`) |
| :--- | :--- | :--- |
| `states` normalized | 480 (thiếu `c1`, `c3` do `BAD_FRAME_MAP`) | **1,440** (`1,432` visible) |
| `landmarks` / `faces` | 600 / 12 | **600 / 12** |
| `events` | 0 (chưa map được `c1`, `c3`) | **4** (`3` confirmed, `1` pending) |
| **Blocker** | **1** (`BAD_FRAME_MAP` trên `c1`/`c3`) | **0** |
| **Error** | **4** (`BAD_GROUP` trên 4 ảnh `g01-c1`) | **0** |
| **Review flags** | 5 (`VISIBILITY_MIN`) | **7** (`1` `EVENT_DURATION`, `6` `VISIBILITY_MIN`) |

### Chi tiết các lỗi đã khắc phục
1. **`BAD_FRAME_MAP` (`g01-c1`, `g01-c3` state exports):** Xuất trực tiếp từ CVAT Job thiếu thẻ `<task><name>` và `<size>480</size>` trong `annotations.xml` -> đã bổ sung metadata `<task>` chuẩn (`day21-g01-state-g01-c1`, `day21-g01-state-g01-c3`).
2. **`BAD_GROUP` (`g01-c1` landmark — 4 ảnh):** Face box và 7 skeletons đều thiếu `group_id` -> đã gán thống nhất `group_id="1"` cho toàn bộ 8 shapes trên mỗi ảnh.
3. **`UNKNOWN_NO_REASON` (`g01-c3` `f15..29`):** Có nhãn `unknown` nhưng thiếu lý do -> đã đặt `review_reason=occlusion`, `can_review=true`.
4. **Overlap `g01-c1-r2`:**
   - Sửa `driver_id` thành `drv-g01`.
   - Sửa `yawn_event=false` tại `f331..359` (29 frames `< 30` frames theo quy tắc sự kiện ngáp) và `eyes_closed_event=false` tại `f193..195` (3 frames `< 16` frames).
   - Đặt `review_reason=partial_event`, `can_review=true` tại `f468..479` (nhắm mắt bị cắt bởi biên cuối clip, 12 frames).
   - Đặt `gaze=road` tại `f193..195` để không phát sinh `UNKNOWN_NO_REASON`.
   - Bổ sung skeleton `moitrong` (8 điểm `p42..p49`) bị thiếu ở `g01-c1_f00143.png` và gán `group_id="1"` cho tất cả ảnh.
5. **7 Review flags còn lại ở `after` (đều đã được reviewer xác nhận hợp lệ trong `review_log.csv`):**
   - `EVENT_DURATION` (1): `g01-c1` `f468..479` (`eyes_closed` 12 frames, `partial_end=1`, trạng thái `pending`).
   - `VISIBILITY_MIN` (6): `g01-c1r` (`longmayphai`), `g01-c2r` (`longmaytrai`, `longmayphai`, `mattrai`, `matphai`), `g01-c3` `f00095` (`songmui`) do che khuất/góc nghiêng thực tế; các điểm khuất được đánh dấu đúng quy tắc.

---

## 3. Kết quả Đồng thuận (`compare --intersect`: `g01-c1` vs `g01-c1-r2`)
- **Events (`eyes_closed` >= 16 frames):** `TP = 2`, `FP = 0`, `FN = 0`, **`F1 = 1.0`** (cả 2 đều bắt đúng 2 sự kiện `f18..33` và `f278..293`, cùng đánh `pending` cho `f468..479`, và cùng loại `yawn` 29 frames `f331..359`).
- **Landmarks (3 anchor frames, 150 points):** `NME = 0.00891` (`errors = 6`).
- **States (480 frames):** `frame_error_rate = 0.0875`
  - `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `yawn_event`, `eyes_closed_event`, `phone_event`: **agreement = `1.0`** (`kappa = 1.0` với các trường đa lớp).
  - `gaze`: **agreement = `0.9125`** (`438` `road->road`, `42` `road->unknown` tại các đoạn nhắm mắt).

---

## 4. Quyết định QC (`qc_summary.json`)
- **Before:** **`Hold`** — do còn blocker `BAD_FRAME_MAP` chưa xử lý và lỗi hệ thống `BAD_GROUP` (`200 / 600 = 33.3%` điểm landmark).
- **After:** **`Release`** — toàn bộ các lớp đều đạt tỷ lệ lỗi xác nhận `0.0%` (`<= 5%`), không còn blocker/error/systemic issue, review hoàn tất:
  - `A_state_frames`: `0 / 1,432` (`0.0%`)
  - `A_landmark_points`: `0 / 600` (`0.0%`)
  - `B_events`: `0 / 4` (`0.0%`)

> *Lưu ý: Quyết định QC chỉ áp dụng cho tập mẫu đã kiểm tra trong bài lab; không phải tuyên bố đánh giá sản phẩm hay chứng nhận Euro NCAP.*
