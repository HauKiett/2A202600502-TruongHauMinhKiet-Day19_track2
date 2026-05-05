# Reflection — Lab 19

**Tên:** Trương Hầu Minh Kiệt
**Cohort:** A20-168-2A202600502
**Path đã chạy:** docker

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Trên golden set 50 queries, mỗi mode thắng trên một loại query khác nhau:

- **`exact`**: BM25 thắng vì query chứa từ kỹ thuật verbatim trong corpus — TF-IDF scoring của BM25 nhận diện keyword chính xác tốt hơn vector embedding.
- **`paraphrase`**: Semantic (vector) thắng vì query dùng từ đồng nghĩa không xuất hiện trực tiếp trong docs — embedding model nắm bắt được nghĩa ẩn mà BM25 bỏ lỡ.
- **`mixed`**: Hybrid (RRF k=60) thắng rõ nhất vì kết hợp signal từ cả hai retriever, bù đắp điểm yếu của từng mode đơn lẻ.

**Khi không nên dùng hybrid:**
1. **Corpus toàn exact terms** (code, số hiệu luật, mã sản phẩm) — BM25 đủ tốt, hybrid thêm chi phí không cần thiết.
2. **Latency budget cực thấp (< 5ms)** — hybrid phải chạy song song 2 retriever rồi fusion, inherently chậm hơn pure BM25.
3. **Corpus rất nhỏ (< 100 docs)** — không đủ signal để RRF tạo ra sự khác biệt có ý nghĩa.

---

## Điều ngạc nhiên nhất khi làm lab này

Điều ngạc nhiên nhất là TTL trong Feast không chỉ là config kỹ thuật mà là quyết định business thật sự — `query_velocity_features` TTL 1 giờ vs `user_profile_features` TTL 30 ngày phản ánh hoàn toàn khác nhau về business semantics, và nếu chọn sai TTL thì hệ thống chạy bình thường nhưng chất lượng kém đi âm thầm.

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: _<tên đồng đội nếu có>_
