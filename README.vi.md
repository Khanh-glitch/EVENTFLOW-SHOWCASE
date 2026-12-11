![Sơ đồ EventFlow: từ đề bài sự kiện đến kế hoạch sản xuất, bảng khối lượng, dự toán và rà soát](media/eventflow-blueprint.svg)

# EventFlow

**Báo giá là bước cuối của kế hoạch sản xuất, không phải bước đầu**

[English](README.md) · [Hồ sơ dự án ↗](https://menniverse.pages.dev/)

EventFlow hỗ trợ lập kế hoạch sản xuất sự kiện. Công cụ đưa một bản yêu cầu thành dự toán mà người phụ trách có thể đối chiếu với những gì thực sự cần tại hiện trường. Nó phục vụ lúc các bên xác định phạm vi, triển khai và duyệt ngân sách phải bàn giao thông tin cho nhau.

## Từ đề bài đến rà soát

1. **Đề bài** — Ghi lại phạm vi và những gì còn phải chốt
2. **Nhu cầu sản xuất** — Viết rõ việc phải làm trước khi gắn chi phí
3. **Bảng khối lượng (BOQ)** — Quy nhu cầu thành lượng và đơn vị để người khác đối chiếu được
4. **Dự toán** — Tính tiền theo khối lượng, nhưng không xem dự toán như đã được duyệt
5. **Rà soát** — Làm rõ những quyết định còn phải kiểm tra trước khi bàn giao

### Một ví dụ ngắn

Một buổi nói chuyện có phần khai mạc và tọa đàm. Đó là hai nhu cầu của chương trình, chưa phải số micro. Đội sản xuất cần xem thiết bị nào dùng chung, lúc nào phải dùng đồng thời, và địa điểm đã có sẵn những gì. Từ đó mới lập từng dòng để bên khác định giá và kiểm tra.

*Ví dụ minh họa, không chứa dữ liệu khách hàng hay đơn giá dự án.*

## Phần tôi thực hiện

**Lê Quốc Khánh** · Ý tưởng sản phẩm và thiết kế quy trình

Tôi xây mô hình từ đề bài đến phạm vi và báo giá, rồi phát triển và thử nghiệm trong quy trình sự kiện. Quyết định chính là tách **cái phải làm** khỏi **cái cuối cùng đưa vào báo giá**: khi ngân sách đổi, đội sản xuất vẫn biết mỗi dòng ra đời để làm gì.

## Nội dung kho này

Đây là **hồ sơ sản phẩm công khai** của một công cụ đang được phát triển lại. Kho chỉ có bài giới thiệu và sơ đồ minh họa, không chứa mã nguồn ứng dụng, hồ sơ khách hàng, báo giá đang làm, đơn giá sản xuất hay dữ liệu kiểm tra. Chưa có liên kết dùng thử công khai trong hồ sơ này.

[Nguồn gốc và phạm vi hình minh họa](MEDIA.md)
