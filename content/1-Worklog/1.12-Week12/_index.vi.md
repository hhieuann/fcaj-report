---
title: "Worklog Tuần 12"
date: 2026-09-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Nộp Workshop đúng hạn 30/11: đủ các phần cá nhân (Tự đánh giá, Chia sẻ), sơ đồ trên site khớp file đã nộp, mỗi người nộp link trên FCAJ Portal.
* Đưa bản cuối `v1.1.0` (admin quản lý sản phẩm, tải ảnh, Hàng mới về) lên prod vì người chấm xem bản trên prod; giữ sơ đồ nộp khớp với prod.
* Sửa lỗi gợi ý "Thường mua kèm" (#571) cho bản sau.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|-----|-----------|--------------|-----------------|----------------|
| 2 | - Làm việc tại văn phòng <br> - Thay ảnh sơ đồ trên Proposal, 5.1 bằng bản nhóm vẽ tay <br> - **Phát hành `v1.1.0` lên prod:** <br>&emsp; + Cắt `release/v1.1.0`, staging xanh <br>&emsp; + PR #584, tag, deploy (Hoàng duyệt) <br>&emsp; + Kiểm prod <br> - Merge 3 PR Dependabot <br> - Tự đánh giá, Chia sẻ, số điện thoại lên site <br> - Kiểm sơ đồ Nhân thêm bucket ảnh, thay file nộp và ảnh trên site <br> - **Nộp Workshop trên FCAJ Portal** <br> - Nộp lại FCAJ Submission (lần 2/3) với sơ đồ mới | 30/11/2026 | 30/11/2026 | [Amazon S3 presigned POST](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html) <br> [GitHub deployment environments](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) |
| 3 | - Đổi tên dự án trên báo cáo thành Black Magic (Hoàng đề nghị) <br> - Thêm lớp FCAJ - FPT - Season 4 và ảnh đại diện ở trang đầu | 01/12/2026 | 01/12/2026 | [Hugo content organization](https://gohugo.io/content-management/organization/) |

### Chi tiết công việc:

#### Thứ 2 (30/11/2026)

* **Làm việc tại văn phòng.**
* **Đối chiếu site với thông báo nộp Workshop:** đủ Proposal, Blogs, Events, Workshop, Worklog tuần 1–11; thiếu Tự đánh giá, Chia sẻ (đang để "Đang cập nhật"), số điện thoại ở trang đầu, worklog tuần 12. Ảnh sơ đồ ở Proposal và 5.1 vẫn là bản AI 23/11: thay bằng bản Nhân vẽ tay ngày 28/11 (render file `.drawio` bằng trình xem diagrams.net, không sửa nội dung), sửa câu giới thiệu thành "nhóm tự vẽ trên draw.io, đối chiếu với code CDK", tách bước 9–11 ở 5.1 cho khớp số trên sơ đồ.
* **Event proof trên Portal:** trong danh sách ngày chỉ 26/09 trùng sự kiện đã ghi (Kickoff FCAJ Buildrathon 2026); 29/09 và 02/10 không phải thứ 7 nên không có; chọn 26/09 với link mục sự kiện 1.
* **Đưa bản cuối lên prod:** Hoàng hỏi đẩy dev lên prod; ban đầu đề xuất giữ `v1.0.1` vì prod phải khớp sơ đồ đã nộp, nhưng người chấm xem bản cuối trên prod nên An chốt phát hành `v1.1.0` hôm nay.
  * Cắt `release/v1.1.0` từ `develop`, nối `main`; deploy staging xanh (smoke 6/6, E2E 51/51); staging trả 200 cho các trang mới, API admin không token trả 401.
  * PR #584 vào `main` (Hoàng duyệt, merge `ce0933b`), tag `v1.1.0`, Hoàng duyệt environment `production`; deploy xanh, smoke 6/6.
  * Kiểm prod: web trùng bản trên staging; `/new-arrivals`, `/image-credits`, `/admin/products`, ảnh sản phẩm trả 200; API admin không token 401; WAF 403; chuột Logitech vẫn tồn 39, giá giữ nguyên (seed không đè dữ liệu thật).
  * Trước khi duyệt, merge 3 PR Dependabot (#581, #582, #583) vào `develop`, deploy dev xanh; không đụng nhánh release.
* **Sơ đồ phải khớp prod mới:** `v1.1.0` thêm bucket ảnh S3, behavior `/product-images/*` của CloudFront và Lambda admin sản phẩm, sơ đồ đã nộp chưa có. Không dùng AI vẽ thêm vào sơ đồ chính (luật FCAJ, góp ý mentor; ô chèn bằng code để lại ID khác draw.io); gửi Nhân 6 bước vẽ tay thêm trên draw.io, có file thì nộp lại `.xml` (lần 2/3).
* **Phần cá nhân của báo cáo:** soạn mẫu Tự đánh giá theo bố cục template trên site của Hoàng (bảng 12 tiêu chí đánh dấu Tốt, Khá, Trung bình, mục Cần cải thiện), kèm gợi ý dẫn chứng; An tự đánh dấu và viết, Claude chỉ sửa chính tả, dịch bản tiếng Anh, đưa lên site. Đưa phần Chia sẻ, đóng góp ý kiến An viết lên site, thêm số điện thoại vào trang đầu.
* **Sơ đồ có bucket ảnh (Nhân vẽ tay):** kiểm file mới: 238/240 ô có ID do draw.io sinh (2 ô còn lại là ô gốc `0`, `1`); đủ icon S3 thứ hai "Product images, OAC", mũi tên CloudFront `/product-images/*, OAC`, ô `catalog-admin` nối bucket bằng "Presigned POST", mũi tên trình duyệt "Upload image (presigned POST)", câu thêm cuối bước 2 (không đánh lại số); render lại thấy không có gì đè nhau. Thay `black-magic-architecture.xml` (bản 28/11 cất vào archive), ảnh sơ đồ ở Proposal và 5.1; summary và 5.1 thêm đường tải ảnh ở bước 2, `catalog-admin` ở bước 5, `v1.1.0` ở mục phát hành, bỏ câu "phát hành sau khi chấm" ở Future work. Nhắn Hoàng, Nhân chép lại Proposal và 5.1.
* **Nộp Workshop trên FCAJ Portal:** tên "Black Magic: Serverless e-commerce with AI product recommendations on AWS", link site báo cáo, link prod, repo, Event Proof ngày 26/09; thời gian 14/09–14/12/2026; Category "Certification Prep" vì kỳ này là OJT của trường FPT, cần chứng chỉ. Trạng thái Pending Review.
* **Nộp lại FCAJ Submission (lần 2/3):** `black-magic-summary.md` và `black-magic-architecture.xml` bản 30/11, sơ đồ có bucket ảnh, khớp prod `v1.1.0`; còn 1 lần dự phòng.

#### Thứ 3 (01/12/2026)

* **Đổi tên dự án thành Black Magic trên báo cáo** (theo đề nghị của Hoàng, tên nhóm trên Portal là Black Magic): viết script chỉ đổi phần chữ, giữ nguyên khối code, `code`, URL và đích link, tên file, và chỗ nói đúng tên repo ("repo shop-ai"); đổi 68 chỗ trên 35 file (Worklog, Proposal, Blogs, Events, Workshop 5.1–5.7, Tự đánh giá). Sửa thêm 2 chỗ bị lặp sau khi đổi ("Black Magic (Black Magic)"). Giữ `shop-ai` ở link repo, lệnh như `cd shop-ai/data`, tên stack và tên file ảnh vì đổi là hỏng link hoặc lệnh. Nhắn Hoàng chép lại phần nhóm.
* **Trang đầu:** thêm dòng "Lớp: FCAJ - FPT - Season 4" dưới Ngành và ảnh đại diện (thu nhỏ còn 360×479, 20 KB) dưới tiêu đề Thông tin sinh viên; kiểm trên GitHub Pages ảnh hiện đúng. Ảnh là thông tin cá nhân, Hoàng và Nhân không chép.

### Kết quả đạt được tuần 12:

* **`v1.1.0` lên prod ngày 30/11:** admin quản lý sản phẩm, tải ảnh, ảnh sản phẩm demo, trang Hàng mới về, logo mới.
* Báo cáo đủ 7 phần theo template, sơ đồ trên site là bản nhóm vẽ tay.
* **Đã nộp Workshop trên FCAJ Portal ngày 30/11**; sơ đồ đã có bucket ảnh, khớp prod `v1.1.0`.
* **Đã nộp lại FCAJ Submission (lần 2/3)** với sơ đồ và summary khớp prod `v1.1.0`.
* Còn lại: Hoàng và Nhân chép phần nhóm rồi nộp link, sửa #571.
