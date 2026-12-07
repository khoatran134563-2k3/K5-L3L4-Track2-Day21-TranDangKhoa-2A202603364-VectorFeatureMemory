# Lab 21 · Tra giao dịch tương tự trong phê duyệt thẻ

**Trần Đăng Khoa · 2A202603364 · `hv2A202603364`**
Intel Core i7-1165G7, 4 lõi vật lý/8 luồng, RAM 16 GB. Windows 11, Ubuntu WSL, Python 3.12.16, Docker Desktop, `compose.yaml` mặc định.

## Phần A. Ngân sách SLO

**A1.** Ngân sách thiết kế 100 ms gồm mạng 15, xác thực và lấy đặc trưng 15, luật nghiệp vụ 10, tra vector 25, mô hình 15, ghi quyết định và trả lời 10, dự phòng 10 ms. Hạn p99 25 ms bảo vệ đuôi độ trễ của bước tra cứu và để lại ngân sách cho các bước đồng bộ. Trung bình có thể che các yêu cầu gần timeout. Cần đo p99 đầu cuối vì phân vị ở từng bước có thể đến từ các giao dịch khác nhau.

**A2.** Exact PaySim trên 70.119 giao dịch có p50 **11,432 ms** và p99 **20,997 ms** ở một client, đủ ngân sách tại điểm đo. Nếu chi phí quét tỷ lệ với số hàng, ngưỡng 25 ms tương ứng `70.119 × 25 / 20,997 ≈ 83.500` hàng. Đây là ngưỡng ước lượng để cân nhắc ANN hoặc thu hẹp tập quét, phụ thuộc cache, tải và phần chi phí cố định. [Fraud, dòng 2](../results/fraud.csv)

**A3.** Đầu gối khoảng **4–8 client**. QPS từ 2.085,6 xuống 1.765,0, p99 từ 3,93 lên 17,44 ms và CPU server từ 3,01 lên 3,72 lõi. Ở 16 client, `L=1872,5 × 8,55/1000≈16,01`, sát 16. Toàn dải có L **1,00–64,22** với 1–64 client. 32 client vượt ngân sách (40,67 ms). Giả sử một lần tra mỗi giao dịch và cân tải đều, lấy mức 8 client làm điểm thiết kế cho **⌈2000/1765⌉ = 2 replica**. Điểm 4 client cho tối thiểu một replica với dư địa QPS nhỏ trong phép đo. Cần xác minh lại với tải đến độc lập và có ghi. [Ramp HNSW ef_search=40, dòng 2–8](../results/ramp.csv) · [Biểu đồ](../results/ramp.png)

## Phần B. Index và chất lượng phát hiện

**B1.** Sweep Cohere, 8 client, cả ba build mặc định (`opt=""`). Lấy điểm có QPS cao nhất trong các điểm đạt recall ≥ 0,90.

|Engine|Núm|Build s|Dung lượng MB|RAM MB|Recall|QPS|p99 ms|Dòng|
|---|---|---:|---:|---:|---:|---:|---:|---:|
|pg-hnsw|ef_search=20|63,4|371,1|882,9|0,9039|2.556,9|16,10|3|
|pg-vchordrq|probes=10|13,0|394,4|913,2|0,9039|1.915,5|10,07|14|
|qd-int8|ef=32|11,1|755,0|854,0|0,9021|2.452,5|6,40|19|

VectorChord build nhanh hơn **4,88×**. Ở cùng recall 0,9039, QPS thấp hơn **25,1%** và p99 thấp hơn trong hai lượt sweep này. IVF+RaBitQ phân cụm và xếp ứng viên bằng mã nén, còn HNSW phải dựng đồ thị. Tăng probes làm tăng lượng ứng viên phải xét. Dung lượng là index PostgreSQL hoặc dung lượng đĩa Qdrant theo engine. Halfvec là phép đo tùy chọn chưa thực hiện. [Sweep](../results/sweep.csv) · [Pareto](../results/pareto.png)

**B2.** Ba lần lặp HNSW ef_search=40 cho **2.225,4 / 2.199,8 / 2.200,5 QPS** và cùng recall **0,9543**. Biên độ **25,6 QPS**, khoảng **1,16%** trung bình. Chênh lệch cỡ đó cần đo lặp, và khi so hai cấu hình nên kiểm biên độ của cả hai. [Sweep, dòng 8–10](../results/sweep.csv)

**B3.** PaySim, một client, k=10. Núm là ef_search cho HNSW và probes cho IVFFlat (lists=265). HNSW m=16 dùng ef_construction=64, m=4 dùng 16. Dòng 3–11 và 12–20 là hai đợt build. [Fraud, dòng 2–25](../results/fraud.csv)

|Dòng|Index|Núm|Fill|Recall|Catch@1%|AUC|p99 ms|
|---:|---|---:|---:|---:|---:|---:|---:|
|2|none|exact|1.0|1.0|0.8915|0.9796|20.997|
|3|HNSW m=16|5|0.5005|0.4859|0.8959|0.9691|0.908|
|4|HNSW m=16|10|1.0|0.9528|0.8915|0.9801|1.139|
|5|HNSW m=16|20|1.0|0.9572|0.8906|0.9801|0.998|
|6|HNSW m=16|40|1.0|0.9609|0.8917|0.9802|1.12|
|7|HNSW m=16|100|1.0|0.9645|0.8917|0.9802|1.416|
|8|HNSW m=4|5|0.5004|0.4529|0.861|0.9592|0.791|
|9|HNSW m=4|10|1.0|0.8044|0.8657|0.9743|0.842|
|10|HNSW m=4|20|1.0|0.8179|0.8677|0.9748|0.825|
|11|HNSW m=4|40|1.0|0.8289|0.8756|0.9758|0.96|
|12|HNSW m=16|5|0.5005|0.4769|0.8599|0.9619|0.661|
|13|HNSW m=16|10|1.0|0.9448|0.8679|0.976|0.966|
|14|HNSW m=16|20|1.0|0.9511|0.8721|0.9769|1.079|
|15|HNSW m=16|40|1.0|0.9595|0.8778|0.978|1.05|
|16|HNSW m=16|100|1.0|0.965|0.8827|0.9785|1.326|
|17|HNSW m=4|5|0.5003|0.4311|0.8588|0.9564|0.656|
|18|HNSW m=4|10|1.0|0.8104|0.8606|0.9722|0.896|
|19|HNSW m=4|20|1.0|0.8231|0.865|0.9729|0.877|
|20|HNSW m=4|40|1.0|0.8332|0.8683|0.9731|0.886|
|21|ivfflat|1|0.9999|0.8789|0.8959|0.9779|0.902|
|22|ivfflat|2|1.0|0.9791|0.8906|0.9792|1.24|
|23|ivfflat|4|1.0|0.9987|0.8915|0.9795|2.156|
|24|ivfflat|8|1.0|0.9999|0.8915|0.9796|3.172|
|25|ivfflat|32|1.0|1.0|0.8915|0.9796|10.297|

**B3a–b.** ef_search=5 giới hạn ứng viên dưới k, fill khoảng 0,50 dù truy vấn thành công. Theo dõi fill và tỷ lệ truy vấn thiếu hàng. So với exact, m=16/ef=5 giảm recall **51,41–52,31 điểm %** nhưng catch đổi **−3,16 đến +0,44 điểm %**. m=4/ef=5 giảm recall **54,71–56,89 điểm %**, catch giảm **3,05–3,27 điểm %**. Độ dao động catch giữa hai build m=16 (**3,60 điểm %**) lớn hơn khoảng cách giữa m=16 và m=4 ở đợt hai (**0,11 điểm %**). Nhãn của láng giềng gần có trọng số cao nên mất cùng số láng giềng có thể cho tác động khác nhau lên catch. Đặt ngưỡng recall cho chất lượng index và catch tại FPR cố định cho chất lượng nghiệp vụ. [Fraud, dòng 2, 3, 8, 12, 17](../results/fraud.csv)

**B3c–d.** IVFFlat probes=4 tạo dư địa độ trễ với p99 **2,156 ms** và cùng catch **0,8915** với exact (20,997 ms). Ngoại suy quét tuyến tính đến 100 triệu hàng cho khoảng **29,9 s** p99, một minh họa chi phí quét. Tỷ lệ gian lận PaySim tăng từ **0,225%** ở tuần 0 lên **2,815%** ở tuần 4. Mẫu gian lận cũ có thể giảm giá trị dự đoán khi phân phối thay đổi. Cần đo catch theo cửa sổ thời gian tại cùng FPR để xác định ảnh hưởng. SLO insert lag giảm trì hoãn sau khi có nhãn. [Fraud, dòng 2, 23](../results/fraud.csv) · [Thống kê PaySim, `fraud_rate_by_week`](../data/paysim/paysim-stats.json)

## Phần C. Lọc và cô lập chi nhánh

Dữ liệu tổng hợp, một client, k=10, ef=40. Mỗi ô ghi **fill / recall / p99 ms (dòng CSV)**. [Branch, dòng 2–22](../results/branch.csv)

|Chế độ|1 · 9,78%|18 · 1,04%|95 · 0,20%|Dòng ngoài|
|---|---|---|---|---:|
|post-filter|0.392/0.3693/1.462 (2)|0.045/0.043/2.287 (9)|1.0/1.0/1.327 (16)|0|
|iterative-strict|1.0/0.9057/3.074 (3)|1.0/0.8853/28.366 (10)|1.0/1.0/1.113 (17)|0|
|iterative-relaxed|1.0/0.9123/2.12 (4)|1.0/0.9317/9.068 (11)|1.0/1.0/1.47 (18)|0|
|exact-btree|1.0/1.0/35.801 (5)|1.0/1.0/13.04 (12)|1.0/1.0/1.674 (19)|0|
|rls|0.392/0.3693/2.697 (6)|0.045/0.043/4.148 (13)|1.0/1.0/3.685 (20)|0|
|rls-iterative|1.0/0.9057/4.071 (7)|1.0/0.8853/20.983 (14)|1.0/1.0/2.034 (21)|0|
|qdrant|1.0/0.9933/4.079 (8)|1.0/1.0/4.289 (15)|1.0/1.0/5.209 (22)|0|

**C1–C2.** Với ứng viên phân bố đều, `40 × share / 10` cho fill **0,3912 / 0,0416 / 0,008**. Post-filter và RLS đều đo **0,392 / 0,045 / 1,000**. Chi nhánh 18 chỉ thấy trung bình 0,45 trên 10 hàng. Test rò rỉ vẫn đạt khi truy vấn gần rỗng, nên cần kiểm fill và recall. Chi nhánh 95 dùng btree bitmap + sort, tính khoảng cách trên toàn bộ tập đã lọc nên recall bằng 1. Exact-btree ở chi nhánh 1 có p99 **35,801 ms**. Chọn exact cho tập ứng viên nhỏ và ANN có lọc khi quét hết vượt ngân sách, với ngưỡng xác định qua đo tải. [Branch, dòng 2, 5, 6, 9, 13, 16–21](../results/branch.csv)

**C3.** Ở chi nhánh 18, strict và relaxed cùng fill 1, nhưng recall **0,8853/0,9317** và p99 **28,366/9,068 ms**. Relaxed cho phép thứ tự tạm thời lệch để quét linh hoạt hơn. Sắp xếp lại ở truy vấn ngoài với CTE materialized để thứ hạng của tập trả về theo khoảng cách. Mức lợi p99 ở đây cần đo lặp trước khi khái quát. [Branch, dòng 10–11](../results/branch.csv)

**C4.** Kết quả theo thứ tự JSON, gồm đối chứng có dòng ngoài chi nhánh. [JSON RLS](../results/leak-20261207-173620.json)

|Phép thử|Thấy được|Ngoài chi nhánh|Ý nghĩa|
|---|---:|---:|---|
|Analyst có ngữ cảnh|1864|0|Cô lập|
|Analyst thiếu ngữ cảnh|0|0|Fail-closed|
|Pool dùng ngữ cảnh phiên|17605|17605|Ngữ cảnh cũ|
|View owner|180000|178136|Quyền owner|
|View invoker|1864|0|Quyền người gọi|
|Hàm definer|10|8|Quyền owner|
|Hàm invoker|2|0|Quyền người gọi|
|ETL đặc quyền|180000|178136|Đặc quyền ETL|

CI kiểm tra bốn bất biến. **Pool:** gắn tenant theo transaction, kiểm thử tái sử dụng connection khi yêu cầu thiếu ngữ cảnh phải bị chặn hoặc trả 0 hàng. **View:** dùng quyền invoker, kiểm tra tập trả về bằng fixture hai tenant. **Hàm:** dùng invoker, giới hạn quyền execute và kiểm tra mọi hàng top-k thuộc tenant đã xác thực. **ETL:** tách vai trò đặc quyền, kiểm tra catalog và membership để vai trò ứng dụng không kế thừa quyền bỏ qua RLS.

**C5.** Qdrant dùng filtered HNSW cho **17.605** điểm ở chi nhánh 1, quét payload index chính xác cho **1.864** và **358** điểm ở hai chi nhánh nhỏ, với ngưỡng khoảng **2.560** vector. Cùng nguyên tắc C2, tập ứng viên nhỏ thuận lợi cho quét exact. Chỉ cho dịch vụ tra cứu truy cập Qdrant qua mạng riêng, tạo filter bắt buộc từ danh tính đã xác thực và từ chối yêu cầu thiếu tenant. Chi phí gồm thêm dịch vụ, kiểm thử và giám sát. [Branch, dòng 8, 15, 22](../results/branch.csv)

## Phần D. Race chính thức

`hv2A202603364` dùng `qd-int8`, `opt=""`, `ef=64`. Cohere, 16 client closed loop, 60 s, 50 insert/s và 4 lượt xoá khách/s. Kết quả **2.049,6 QPS**, recall **0,9522**, p99 **21,22 ms**, insert lag p99 **0,114 s**, erasure lag p99 **0,130 s**, **0 ghost**, **0 lỗi**. Write ratio `min(2995/3000, 239/240)=99,58%`, làm tròn thành 0,996 ở leaderboard. Đạt **6/6 SLO**, dùng **1/3 lượt**. [Leaderboard, dòng 2](../results/leaderboard.csv) · [Nhật ký, dòng 2](../results/race-attempts.csv) · [JSON, `load`, `writes`, `ghost_hits`, `recall_after_churn_exact`](../results/race-hv2A202603364-qd-int8-20261207-174926.json)

1. Ramp HNSW ở 16 client đã có p99 **23,59 ms**, nên cần kiểm thêm dưới tải ghi và xoá. [Ramp, dòng 6](../results/ramp.csv)
2. Trong sweep Qdrant, ef=64 tăng recall từ **0,9021** lên **0,9491** so với ef=32, đổi lại QPS đọc giảm từ **2.452,5** xuống **2.004,1**. [Sweep, dòng 19–20](../results/sweep.csv)
3. Giữ dư địa recall vẫn cần kiểm nghiệp vụ vì IVFFlat probes=4 có recall **0,9987** và cùng catch **0,8915** với exact trên PaySim. [Fraud, dòng 2, 23](../results/fraud.csv)
4. Qdrant ở chi nhánh 18 đạt fill **1** và p99 **4,289 ms**, tạo cơ sở thử filter bắt buộc qua dịch vụ. [Branch, dòng 15](../results/branch.csv)
5. Bốn lượt dượt ef=64 đạt cả sáu ngưỡng với p99 **16,37–22,34 ms**, hỗ trợ lựa chọn dưới tải hỗn hợp. [1](../results/churn-qd-int8-20261207-173115.json) · [2](../results/churn-qd-int8-20261207-174218.json) · [3](../results/churn-qd-int8-20261207-174335.json) · [4](../results/churn-qd-int8-20261207-174451.json)

## Phần E. Memo gửi hội đồng rủi ro

**Đề xuất.** Thử Qdrant riêng làm chỉ mục phục vụ, giữ PostgreSQL làm nguồn hồ sơ và lineage. Race đạt **2.049,6 QPS**, p99 **21,22 ms**, recall **0,9522**. Qdrant có fill **1** ở chi nhánh khoảng 1% trên dữ liệu tổng hợp. Mốc catch@1% **0,8915** là exact PaySim. Cần đo catch riêng cho ef=64 trước khi dùng trong quyết định giao dịch. [Race, dòng 2](../results/leaderboard.csv) · [Branch, dòng 15](../results/branch.csv) · [Fraud, dòng 2](../results/fraud.csv)

**Cô lập và xoá.** Bắt buộc filter tenant từ danh tính đã xác thực và chặn truy cập Qdrant trực tiếp. Dùng bốn đối chứng RLS ở C4 để thiết kế kiểm tra phòng vệ. Rủi ro còn lại gồm ánh xạ sai danh tính và quyền tài khoản dịch vụ quá rộng. Dùng lineage theo customer_id để thu hồi toàn bộ point và kiểm tra kết quả truy vấn. Erasure lag p99 **0,130 s** và 0 ghost chỉ mô tả luồng phục vụ trong lab. Xác minh, xử lý ngoại lệ và bản sao thuộc quy trình theo NĐ 356 Điều 5 khoản 4, gồm phản hồi trong hai ngày làm việc và xử lý thông thường trong 20 ngày. VACUUM và optimizer thu hồi dung lượng theo vòng đời lưu trữ. Xoá an toàn theo Luật 91 Điều 14 khoản 3 còn cần kiểm soát snapshot, bản sao, khoá và phục hồi. Nếu pháp chế xác nhận ngoại lệ theo Điều 14 khoản 2 và Điều 19, thiết kế đề xuất giữ hồ sơ bắt buộc trong kho hạn chế và loại vector khỏi tra cứu thông thường. [Race, dòng 2](../results/leaderboard.csv) · [Ghi chú pháp lý](../docs/LEGAL_NOTES.md)

**Vận hành.** Giả định luồng phê duyệt phải chạy 24/7 và không chấp nhận ngừng ngoài kế hoạch, lấy cấp 3 ở TT 09/2020 Điều 5 khoản 4 điểm c làm giả định thiết kế, cần xác nhận cấp toàn hệ thống theo khoản 7. Lịch sử giao dịch thuộc NĐ 356 Điều 4 khoản 1 điểm k. Vector còn liên kết với khách qua lineage, vì vậy đề xuất bảo vệ như dữ liệu cá nhân nhạy cảm và phân loại hạn chế nội bộ. Thiết kế mã hoá khi lưu và chống thất thoát theo Điều 4 và 8 TT 09. Qdrant cần vận hành riêng cho sao lưu và thử khôi phục (Điều 22), log tập trung (Điều 26), chủ quản tài khoản dịch vụ và kiểm soát quản trị (Điều 28), phân quyền tối thiểu (Điều 30). Xác nhận văn bản hiện hành và phân loại với bộ phận tuân thủ trước triển khai. [Ghi chú pháp lý](../docs/LEGAL_NOTES.md)

**Rollback và giới hạn.** Chạy canary theo dõi catch tại FPR cố định, giữ tuyến luật đã phê duyệt và cờ chuyển tuyến khi catch giảm, với mục tiêu diễn tập dưới 5 phút chưa được đo. Giữ hiệu lực xoá khi đổi tuyến hoặc khôi phục snapshot. PaySim và dữ liệu chi nhánh là mô phỏng, Cohere là proxy độ khó, closed loop có thể đánh giá thấp đuôi độ trễ và tập 100K nằm gọn trong RAM.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo:
Công cụ: ChatGPT và Codex.

Phạm vi: Giải thích đề bài, xử lý lỗi môi trường, phân tích số liệu và kiểm tra hồ sơ.


Kiểm chứng: Đã kiểm tra lại.