# Football Intelligence Dashboard — Project Context & History

> **Mục đích:** Tài liệu bàn giao bối cảnh dự án giữa các cuộc trò chuyện ChatGPT và ghi lại các quyết định kiến trúc.  
> **Cập nhật lần cuối:** 2026-12-31  
> **Trạng thái:** Tài liệu thiết kế đang được hoàn thiện. Bản nháp Revision 3.3 (đã áp dụng D1 đến D5 và chính sách nguồn dữ liệu cho AI), chờ chủ dự án review. Final Design Approval chưa có; chưa bắt đầu coding.

> **Lịch chạy hiện hành (chủ dự án duyệt 2026-12-31):** đúng 3 lần/ngày, `Asia/Ho_Chi_Minh`: `R06` 06:00, `R12` 12:00, `R18` 18:00. Lịch 4 lần/ngày (06:00, 12:00, 17:00, 22:00) và quy tắc kiểm tra mỗi giờ đã `SUPERSEDED`.  
> **Đặc tả hiện hành:** `docs/DESIGN_SPECIFICATION_V3.1.md` (tên file giữ nguyên, nội dung là Revision 3.3). Các bản trước được giữ nguyên trong `docs/history/V3.1/` và `docs/history/V3.2/`.

## 1. Tổng quan dự án

Football Intelligence Dashboard là website tổng hợp dữ liệu bóng đá và phân tích trước trận từ nhiều nguồn.

| Thuộc tính | Quyết định hiện tại |
|---|---|
| Người dùng | Khoảng 10 người/ngày |
| Phạm vi | Chia sẻ URL với bạn bè, không quảng bá, không đăng nhập. Ai có URL đều truy cập được |
| Ngôn ngữ | Tiếng Việt |
| Giải đấu | 7 giải đấu lớn châu Âu |
| Live Score | Không triển khai |
| SQL Database | Không sử dụng |
| Ưu tiên | Chi phí thấp, đơn giản, dễ vận hành |
| Trạng thái | Bản nháp thiết kế Revision 3.3 chờ review, chưa coding |

Mục tiêu:
- Xem lịch thi đấu và kết quả của 7 giải.
- Chọn giải đấu và ngày để xem danh sách trận.
- Xem phân tích trước trận khi chọn trận chưa diễn ra.
- Tổng hợp Football API, RSS và nguồn công khai được phép truy cập.
- Dùng AI hỗ trợ phân loại, đánh giá và tổng hợp.
- Cache kết quả để giảm request và chi phí.

## 2. Phạm vi giải đấu

| Mã | Giải đấu |
|---|---|
| `UCL` | UEFA Champions League (C1) |
| `UEL` | UEFA Europa League (C2) |
| `EPL` | Premier League (NHA) |
| `LALIGA` | LaLiga |
| `SERIE_A` | Serie A |
| `LIGUE_1` | Ligue 1 |
| `BUNDESLIGA` | Bundesliga |

## 3. Giao diện và bố cục

Định hướng:
- Professional Football Dashboard.
- Light Mode và Dark Mode.
- Balanced density.
- Desktop 3 cột, tablet 2 cột, mobile 1 cột.
- Cột trái: danh sách giải đấu.
- Trung tâm: lịch thi đấu và thông tin trận.
- Cột phải: bảng xếp hạng và kết quả 5 trận gần nhất.

Stack giao diện dự kiến: Next.js App Router, React, TypeScript, Tailwind CSS, shadcn/ui, Lucide React, Recharts, Zustand, TanStack Query, Zod, date-fns/date-fns-tz.

## 4. Quy tắc chọn ngày và lọc trận

### Bộ chọn ngày
- Hiển thị tối đa 7 ngày liên tiếp.
- Ngày hiện tại luôn ở vị trí thứ 2.
- Ngày đầu tiên là hôm qua; năm ngày tiếp theo là tương lai.
- Khi sang ngày mới, danh sách tự dịch chuyển.
- Múi giờ: `Asia/Ho_Chi_Minh`.

Ví dụ ngày hiện tại 29/12:
`28/12 → 29/12 → 30/12 → 31/12 → 01/01 → 02/01 → 03/01`

### Điều kiện hiển thị
Người dùng bắt buộc chọn giải đấu và ngày thi đấu. Chỉ sau khi chọn đủ hai điều kiện mới hiển thị danh sách trận.

### Trận đã diễn ra
- Hiển thị lịch thi đấu và kết quả.
- Click trận không mở chi tiết.
- Không hiển thị Live Score hoặc diễn biến trực tiếp.
- Kết quả được đồng bộ lúc 06:00 sáng ngày tiếp theo; lúc 12:00 kiểm tra lại các trận còn chờ kết quả hoặc vừa đủ điều kiện.
- Job cần xử lý trận hoãn, hủy, kết thúc muộn và kết quả được điều chỉnh; không chỉ dựa vào ngày lịch.

### Trận chưa diễn ra
Click mở chi tiết trước trận gồm:
1. Đội hình dự kiến.
2. Sơ đồ chiến thuật.
3. Chấn thương / Treo giò.
4. Dự đoán: chủ nhà thắng, hòa, khách thắng; tổng 100%.

### Trận đang diễn ra
Không có Live Score. Có thể giữ thông tin lịch thi đấu nhưng không cập nhật tỷ số trực tiếp. Kết quả chỉ cập nhật ở lần chạy 06:00 hoặc 12:00 đủ điều kiện tiếp theo.

## 5. Trạng thái và độ tin cậy dữ liệu

Đội hình:
- `UNKNOWN`: chưa có thông tin.
- `PREDICTED`: đội hình dự kiến.
- `CONFIRMED`: đội hình chính thức.

Không trình bày đội hình dự kiến như đội hình chính thức.

Mỗi dữ liệu phân tích nên giữ provenance:
- `providerId`
- `externalId`
- `sourceName`
- `sourceUrl`
- `publishedAt`
- `retrievedAt`
- `collectedAt`
- `dataHash`

Phân biệt rõ dữ liệu chính thức từ provider, thông tin dự kiến/nhận định từ nguồn và nội dung AI tổng hợp/suy luận.

AI commentary không được nhập chung vào phép tính dự đoán của provider nếu chưa có quy tắc riêng được phê duyệt.

## 6. Kiến trúc kỹ thuật V1 — không SQL

### Quyết định
Không triển khai PostgreSQL, MySQL hoặc Prisma trong V1.

Kiến trúc:
**Next.js + Vercel + Upstash Redis + Football API + RSS + Claude API + Scheduler.**

Redis là nơi lưu trữ dữ liệu phục vụ V1, không chỉ là cache ngắn hạn. Cần có cơ chế phục hồi khi Redis mất hoặc hết hạn.

| Thành phần | Công nghệ/dịch vụ |
|---|---|
| Frontend | Next.js App Router, React, TypeScript |
| UI | Tailwind CSS, shadcn/ui, Lucide React |
| Charts | Recharts |
| Client state | Zustand |
| Data fetching | TanStack Query |
| Validation | Zod |
| Date/time | date-fns, date-fns-tz |
| Storage | Upstash Redis |
| Hosting | Vercel |
| Scheduler | Upstash QStash (khuyến nghị); Vercel Schedules (beta) là phương án dự phòng |
| Football data | API-Football hoặc provider được đánh giá |
| News | RSS miễn phí |
| AI | Claude API |
| SQL/ORM | Không dùng |

Luồng dữ liệu:

```text
External Sources
  ├── Football API
  └── Approved RSS/Atom feeds
          |
          v
Background Collector
          |
          v
Normalize → Validate → Deduplicate
          |
          v
Source Reliability / Change Detection
          |
          v
AI Analysis (only when meaningful changes exist)
          |
          v
Upstash Redis
          |
          v
Next.js API / Server Components
          |
          v
Dashboard
```

Frontend không gọi trực tiếp Football API, RSS provider hoặc Claude API. Secrets chỉ lưu ở backend environment variables.

## 7. Redis Storage Design

Mọi key có tiền tố `football:{env}:v1:`. Mỗi trận chỉ lưu một lần; key theo ngày và theo đội chỉ chứa mã trận. Một số key chính:

```text
match:{matchId}
idx:day:{code}:{date}
idx:pending
pred:{matchId}
ai:analysis:{matchId}
quota:{providerId}:{quotaDay}
run:{runId}
run:selection:{runId}
```

Danh mục đầy đủ: mục 12.3 của đặc tả V3.1. Bộ key cũ (`football:fixtures:...`, `football:results:...`, `football:analysis:...`, `football:sync:status:...`) đã `SUPERSEDED`.

Ví dụ object phân tích của bản thiết kế cũ (`SUPERSEDED`, giữ làm lịch sử; mô hình hiện hành ở mục 11 và 17.6 của đặc tả V3.1):

```json
{
  "matchId": "match_10001",
  "generatedAt": "2026-12-29T10:00:00Z",
  "nextUpdateAt": "2026-12-29T11:00:00Z",
  "sourceCount": 8,
  "lineup": {
    "status": "PREDICTED",
    "home": [],
    "away": []
  },
  "tactics": {},
  "absences": [],
  "prediction": {
    "homeWin": 45,
    "draw": 28,
    "awayWin": 27
  },
  "sources": []
}
```

### TTL và refresh policy

| Dữ liệu | Chính sách đề xuất |
|---|---|
| Danh sách giải đấu | Không hết hạn; kiểm tra lúc 12:00 thứ Hai nếu còn quota |
| Fixtures | 18:00 mỗi ngày; 06:00 khi cần |
| Results | 06:00 chủ động ghi đè; 12:00 đối soát trận còn chờ; không chỉ dựa TTL |
| Lineup | 18:00, khi có dữ liệu |
| Tactics | 12:00, nếu còn quota; nếu bỏ qua thì giữ số liệu cũ kèm ngày |
| Injuries/suspensions | 18:00 mỗi ngày |
| Prediction của provider | Request lần đầu: 12:00, hoặc 18:00 nếu chưa có phản hồi thành công (đều thiết yếu). Request lần hai, kể cả khi provider đã phản hồi nhưng không có dữ liệu: tùy chọn, chỉ khi còn quota |
| AI analysis | 18:00, chỉ khi có thay đổi quan trọng |
| News metadata | Mỗi lần chạy: 06:00, 12:00, 18:00 |

Chính sách cũ (fixtures 6 giờ/lần; lineup, chấn thương và tin tức mỗi giờ): `SUPERSEDED` ngày 2026-12-31. Danh mục key và TTL đầy đủ nằm ở mục 12 của đặc tả V3.1.

Cần có TTL, cache invalidation, retry/backoff, idempotency, lock tránh chạy trùng, stale data fallback, logging, quota tracking và khả năng rebuild/re-fetch khi cache mất.

## 8. Data pipelines và lịch chạy

Tách thành ba pipeline.

### Pipeline A — Fixtures và kết quả
- Lấy lịch từ Football API.
- Chuẩn hóa theo 7 giải.
- Lưu Redis.
- Refresh lịch lúc 18:00 và lúc 06:00 khi cần (6 giờ/lần: `SUPERSEDED`).
- Kết quả cập nhật lúc 06:00 ngày tiếp theo, đối soát thêm lúc 12:00.
- Retry và kiểm tra thay đổi kết quả.

### Pipeline B — News và pre-match analysis
Nguồn: Football APIs đã duyệt và nguồn web đáng tin cậy đã duyệt. Nguồn web chỉ được lấy qua RSS/Atom feed đã công bố và đã được duyệt; danh sách nguồn chưa chốt (G5, G17). Không giả định có thể crawl mọi bài công khai.

Quy trình:
1. Thu thập.
2. Normalize.
3. Deduplicate theo canonical URL, hash và nội dung chuẩn hóa.
4. Match entity với đội bóng, cầu thủ, giải đấu, trận.
5. Đánh giá độ tin cậy và độ mới.
6. Change detection.
7. AI phân loại/trích xuất.
8. Chỉ chạy phân tích sâu nếu thay đổi đủ quan trọng.
9. Ghi kết quả vào Redis.

Không sao chép toàn văn bài báo nếu không có quyền. Ưu tiên metadata, tiêu đề, snippet được phép, attribution và link bài gốc.

### Pipeline C — Daily result sync
- Chạy 06:00 `Asia/Ho_Chi_Minh`; 12:00 chạy lại cùng quy tắc chọn trận, với danh sách trận được lưu cố định cho mỗi lần chạy.
- Lấy các trận đã kết thúc cần đồng bộ.
- Kiểm tra trạng thái và kết quả từ provider.
- Cập nhật Redis.
- Xóa/làm mới cache liên quan.
- Ghi log, retry khi lỗi.
- Có thể reconciliation nếu kết quả thay đổi sau lần sync chính.

### Lịch tổng hợp

Đúng 3 lần chạy theo lịch mỗi ngày, duyệt ngày 2026-12-31:

| Lần chạy | Giờ Việt Nam | Nhiệm vụ |
|---|---|---|
| `R06` | 06:00 | Kết quả, bảng xếp hạng, lịch thi đấu khi cần, đối soát trận kết thúc muộn, sao lưu |
| `R12` | 12:00 | Đối soát kết quả còn chờ và trận vừa đủ điều kiện, request prediction lần đầu cho các trận đã có giờ, chỉ số chiến thuật nếu còn quota |
| `R18` | 18:00 | Lịch thi đấu, chấn thương/treo giò, request prediction lần đầu cho trận chưa có phản hồi thành công, đội hình khi có, dữ liệu tùy chọn nếu còn quota, AI khi có thay đổi quan trọng |

Tin RSS được lấy trong cả 3 lần chạy. Kiểm tra quota và tình trạng hệ thống là một phần của mỗi lần chạy. Không có lịch thứ tư và không polling mỗi giờ.

Lịch sử:

| Lịch cũ | Trạng thái |
|---|---|
| Fixtures 6 giờ/lần; tin tức và chấn thương 1 giờ/lần; kết quả 06:00 | `SUPERSEDED` ngày 2026-12-31 |
| 4 lần/ngày: 06:00, 12:00, 17:00, 22:00 | `SUPERSEDED` ngày 2026-12-31 |

Nếu dữ liệu không đổi thì không gọi lại AI.

### Prediction lần đầu tại `R18`

Ba khái niệm không dùng thay cho nhau:
- **Request prediction lần đầu** (first prediction request): lần gọi provider đầu tiên cho một trận, gồm cả các lần thử lại cho đến khi có phản hồi thành công.
- **Phản hồi thành công** (successful provider response): provider đã trả lời thành công, dù có hay không có dữ liệu prediction.
- **Dữ liệu prediction lần đầu** (first prediction data): dữ liệu provider trả về và đã được lưu.

| Tình huống tại `R12` | Tại `R18` |
|---|---|
| Chưa gửi request (chưa có giờ, trận vừa vào khung phân tích, bị từ chối vì quota) | Thiết yếu: gửi request lần đầu |
| Request lỗi | Thiết yếu: thử lại |
| `R12` không chạy | Thiết yếu: gửi thay, không tính trùng |
| Phản hồi thành công nhưng không có dữ liệu | Chỉ tùy chọn: hỏi lại như request lần hai nếu còn quota |
| Đã lưu dữ liệu | Không gửi lại request lần đầu |

- Mọi lần lỗi và thử lại đều tính vào quota. Request thiết yếu của `R18` được giữ chỗ quota từ `R12`.
- Mức dự phòng: 1 trận (ngày trung bình) và 2 trận (ngày cao điểm). Đây là số tạm tính, chưa có dữ liệu; sẽ đo trong phase 3.
- Nếu không đủ quota: `R18` từ chối request, ghi `SKIPPED_BUDGET`, lần chạy là `PARTIAL` và cảnh báo chủ dự án.
- Chỉ lùi sang `R12` hôm sau nếu trận đá **sau 13:30** và không muộn hơn 18:45; request vẫn là thiết yếu. 13:30 là hạn chót đã có của `R12`, tức là cách giờ chạy hơn 90 phút; đây không phải cam kết về tốc độ provider. Trận đá từ 13:30 trở về trước, kể cả đúng 12:00 hoặc 12:01, không được lùi: từ chối là kết quả cuối cùng.
- Khi chưa lưu dữ liệu prediction, nhận định AI phải ghi rõ là chưa có dữ liệu dự đoán và không được ngụ ý là có.

## 9. AI Change Detection và Prediction Integrity

### AI strategy
- Claude Haiku: phân loại tin, trích xuất chủ đề. (Vai trò phát hiện thay đổi: `SUPERSEDED`, xem dòng cập nhật bên dưới.)
- Claude Sonnet: phân tích chuyên sâu khi có thay đổi quan trọng.
- Cập nhật 2026-12-31: việc xác định thay đổi quan trọng trong dữ liệu bóng đá dùng quy tắc cố định trong code; Haiku phân loại tin và kiểm tra câu nhận định (đặc tả V3.1, mục 17).
- Không gọi AI theo từng lượt truy cập.
- Không phân tích lại nếu dữ liệu không đổi.
- Chỉ gửi dữ liệu liên quan, tránh đưa toàn bộ bài viết dài vào prompt.
- Lưu generatedAt, sourceCount, source references và analysis version.

### Nguồn dữ liệu cho AI (bắt buộc, 2026-12-31)
Mọi phân tích của AI phải dựa trên dữ liệu lấy từ API đã duyệt và nguồn web đáng tin cậy đã duyệt (đặc tả, mục 17.8):
- Mỗi câu có tính sự kiện phải truy được về bằng chứng, với đủ 8 trường provenance ở mục 5.
- Phân biệt: dữ liệu API, thông tin từ web ("Theo {nguồn}"), nhận xét của AI, và dữ liệu còn thiếu (`GAP`).
- Không dùng kiến thức có sẵn của mô hình để thay dữ liệu còn thiếu. Thiếu bằng chứng thì AI không được nêu.
- Dữ liệu cũ không được trình bày như hiện tại. Nguồn mâu thuẫn: không nêu bên nào, chỉ ghi là thông tin chưa thống nhất.
- Tin từ một nguồn không chính thức duy nhất không được đưa vào nhận định.
- AI không tự tạo xác suất thắng/hòa/thua.
- Giới hạn độ cũ của tin web **chưa chốt**; trước khi chốt, AI không dùng tin web.

### Duyệt và xuất bản nhận định AI (D4)
- Gate A6: review 30 trường hợp và chi phí đo được, trước khi bật AI production. Đây là mẫu bắt buộc duy nhất.
- 14 ngày đầu ở production: chế độ `MANUAL_REVIEW`; chủ dự án duyệt mọi nhận định trước khi xuất bản, theo 6 tiêu chí chất lượng (mục 18.7).
- Chỉ chuyển sang `AUTO` khi đủ cả 5 điều kiện và chủ dự án duyệt rõ ràng. Hết 14 ngày không tự động chuyển.

### Prediction
- Tách prediction của provider khỏi AI commentary.
- Chuẩn hóa xác suất về cùng thang đo.
- Kiểm tra missing values, duplicate forecaster/provider và nguồn không hợp lệ.
- Mỗi forecaster chỉ có một phiếu trong phép tổng hợp.
- Kiểm tra tổng xác suất và xử lý rounding.
- Thể hiện mức độ bất đồng giữa các nguồn.
- Không tạo tỷ lệ giả khi không đủ dữ liệu.

Threshold cần hiệu chỉnh bằng dữ liệu thực, không coi ngưỡng thử nghiệm là quy tắc cố định.

## 10. Truy cập và bảo mật

Quyết định D3 (2026-12-31): **không đăng nhập.** Bỏ Google OAuth, email OTP, allowlist email, login/logout, session và lưu session trong Redis. Quyết định cũ "allowlist email, mỗi người một tài khoản" đã `SUPERSEDED`.

> **Chia sẻ URL không phải là kiểm soát truy cập.** Bất kỳ ai có URL đều mở được website và có thể chuyển tiếp cho người khác.

- API công khai chỉ đọc; vẫn kiểm tra dữ liệu đầu vào ở backend.
- Rate limit theo địa chỉ mạng, vì không còn người dùng.
- Job endpoint chỉ nhận request có chữ ký QStash hợp lệ.
- Secrets trong backend environment variables; không để API key trong browser bundle.
- Khuyến nghị `noindex` để hạn chế công cụ tìm kiếm; đây không phải biện pháp bảo mật.
- Preview chỉ dùng dữ liệu mẫu, không có secret production, và được bảo vệ bằng Vercel Authentication nếu xác minh được (G12).
- Không có trang quản trị, API quản trị hay route ẩn trên website. Chủ dự án vận hành bằng **CLI trên máy cá nhân** (D5, phương án A; mục 21.4): xem bằng credential chỉ đọc; mọi thay đổi gửi qua QStash tới job endpoint có chữ ký sẵn có, phải xác nhận và được ghi audit. Credential lưu trong kho bảo mật của hệ điều hành. Còn phải xác minh ở G16.
- Traffic công khai có thể dùng hết quota lệnh Redis và làm hỏng các lần chạy theo lịch; phải xử lý ở G15 trước khi đưa dữ liệu thật lên production.

Cần xác nhận điều khoản Vercel Hobby cho mục đích cá nhân/phi thương mại (G12), và điều khoản provider cho phép hiển thị trên website không giới hạn truy cập (G2).

## 11. Ngân sách tham khảo

Quy mô: khoảng 10 người dùng/ngày, website chia sẻ bằng URL, RSS miễn phí, AI chỉ phân tích khi có thay đổi quan trọng.

| Nhà cung cấp | Gói/định hướng | Dự toán/tháng |
|---|---|---:|
| Vercel | Hobby | $0 |
| Upstash Redis | Free | $0 |
| Upstash QStash | Free, nếu dùng | $0 |
| API-Football | Free, thử nghiệm quota và coverage | $0 |
| RSS | Nguồn miễn phí | $0 |
| Claude API | Pay-as-you-go, chỉ từ phase 6 | Tối đa $3 (D1) |
| Domain | Tùy chọn | $0 hoặc khoảng $1–2 quy đổi/tháng |

**Mục tiêu ngân sách ban đầu:** khoảng $1–5/tháng, dự phòng $10/tháng. Ngân sách tổng sẽ được chốt sau POC, tại gate A0 (D1).

**Quyết định D1 (2026-12-31):**
- Chạy POC thực tế trước, rồi mới chốt ngân sách tổng.
- Claude API tối đa $3/tháng. Phase 0–5 không tích hợp và không mua Claude API; phát triển bằng Claude Pro và Claude Code. POC Claude API được phép ở phase 6.
- POC đo token, chi phí, độ trễ, chất lượng và hiệu quả tối ưu. AI production chưa được duyệt cho đến khi chủ dự án xem kết quả.
- Ước tính: $3 đủ cho khoảng 31 nhận định/tháng sau khi trừ phân loại tin, nên đa số trận sẽ không có nhận định.

Đây là dự toán, không phải cam kết giá. Cần kiểm tra giá và điều khoản hiện hành trước khi đăng ký. Nếu API-Football Free không đủ quota hoặc coverage, có thể cần nâng Pro (mức tham khảo đã thảo luận: $16/tháng; nguồn khác ghi $19; chưa xác minh).

### Giới hạn quan trọng
- Vercel Hobby Cron không hỗ trợ chạy mỗi giờ; chỉ tối đa một lần/ngày theo giới hạn đã thảo luận.
- Có thể dùng QStash Free để gọi endpoint theo lịch; cần kiểm tra quota và bảo vệ endpoint.
- Upstash Redis Free có quota; theo dõi commands và bandwidth.
- API-Football Free có giới hạn 100 requests/ngày theo bảng giá đã tham khảo; cần đo request thực tế. Ước tính với 3 lần chạy (chưa phải số đo từ provider):

  | Ngày trung bình / cao điểm | Thiết yếu | Tùy chọn | Tổng dự kiến |
  |---|---|---|---|
  | Thứ Ba đến Chủ Nhật | 63 / 78 | 45 / 94 | 108 / 172 |
  | Thứ Hai, tối đa | 63 / 78 | 52 / 101 | 115 / 179 |

  Thứ Hai có thêm tối đa 7 request tùy chọn để kiểm tra giải đấu và mùa giải; số này không nằm trong tổng của ngày thường. Mục tiêu dùng tối đa 80% quota đã xác minh, trần 90%. Với quota 100, ngày cao điểm chỉ còn dư 2 request so với mục tiêu; phần tùy chọn không vừa sẽ bị bỏ qua.
- Chi phí AI phụ thuộc token, số lần thay đổi và độ dài nguồn.
- Giá có thể thay đổi; kiểm tra trang chính thức trước khi triển khai.

Nguồn:
- Vercel: https://vercel.com/pricing
- Upstash Redis: https://upstash.com/pricing/redis
- Upstash QStash: https://upstash.com/pricing/qstash
- API-Football: https://www.api-football.com/pricing
- Anthropic: https://www.anthropic.com/pricing

## 12. Môi trường phát triển và GitHub

Repository: https://github.com/duongtanvinh/football-intelligence

Môi trường đã ghi nhận:
- Node.js `v26.15.1`.
- npm/npx `11.2.3`.
- PowerShell có thể gặp Execution Policy với `npm.ps1`/`npx.ps1`; dùng `npm.cmd`, `npx.cmd` hoặc bypass trong session nếu cần.
- Không thay đổi Execution Policy vĩnh viễn nếu không cần.

Claude Code project-level Skills đã cài và xác minh:
1. `frontend-design`
2. `dashboard-design`
3. `web-design-guidelines`
4. `vercel-react-best-practices`
5. `vercel-composition-patterns`
6. `shadcn`

Tài liệu đã có:
- `DESIGN_SPECIFICATION.md` V2 (lịch sử).
- `DESIGN_REVIEW_REPORT.md`.
- `ENVIRONMENT_READINESS_REPORT.md`.
- `SKILL_INSTALLATION_REPORT.md`.
- `DESIGN_SPECIFICATION_V3.1.md` (đặc tả hiện hành, Revision 3.3), `DESIGN_V3.1_CHANGELOG.md`, `DESIGN_V3.1_OPEN_DECISIONS.md`.
- `DESIGN_SPECIFICATION_V3.md`, `DESIGN_REVIEW_V3.md` (lịch sử).
- `history/V3.1/`, `history/V3.2/`: các bản trước của bốn tài liệu, không chỉnh sửa (lịch sử).

Git trước đó ở branch `main`, remote `origin` đúng. Có các file untracked `.claude/` và report; cần kiểm tra `.gitignore`, tránh commit secrets. Không khởi tạo Git lần nữa.

## 13. Những điểm còn phải chốt / xác minh

1. API-Football Free có đủ coverage cho cả 7 giải và endpoint cần thiết không? Làm proof-of-concept và đo quota.
2. Chọn danh sách RSS cụ thể; kiểm tra feed, ngôn ngữ, chất lượng và điều khoản.
3. Kiểm tra model ID và giá Claude hiện hành; không hardcode giá ước tính cũ.
4. Đặc tả V3.1 đề xuất QStash; còn phải xác minh cron, timezone, retry, signing và quota (G7).
5. ~~Fixtures refresh 6 giờ/lần có đáp ứng độ mới dữ liệu không?~~ Đã chốt 2026-12-31: 3 lần chạy/ngày.
6. ~~Lineup có thể cần kiểm tra sát giờ đấu hơn.~~ Đã chốt 2026-12-31: chỉ kiểm tra lúc 18:00; đội hình chính thức thường chưa có trước giờ bóng lăn.
7. Redis TTL, key schema, backup và phục hồi đã được đặc tả (mục 12 đến 14); còn phải thử nghiệm (G6, G10).
8. ~~Allowlist email, mỗi người một tài khoản.~~ Đã chốt lại 2026-12-31 (D3): không đăng nhập, chia sẻ bằng URL.
9. Cách tính prediction và thể hiện bất đồng nguồn đã được đặc tả (mục 8). Đã chốt D2: được hiển thị một nguồn có ghi rõ tên. Còn mở: nguồn thứ hai (G3), cơ sở 90 phút (G14, bắt buộc trước khi hiển thị).
10. D1 đến D5 đã được chủ dự án quyết định ngày 2026-12-31. Còn chờ chủ dự án: ngân sách tổng tại gate A0, giới hạn độ cũ của tin web và danh sách nguồn web (G5, G17). Danh sách đầy đủ: `DESIGN_V3.1_OPEN_DECISIONS.md`.

## 14. Trạng thái công việc

| Hạng mục | Trạng thái |
|---|---|
| GitHub repository | Đã tạo |
| Node.js và môi trường | Đã thiết lập |
| 6 Claude Code Skills | Đã cài và xác minh |
| Design Specification V2 | Lịch sử, đã được V3.1 thay thế |
| Design Review Report (V2), Design Review V3 | Đã tạo |
| Design Specification V3.1, revision 3 | Lịch sử, lưu trong `docs/history/V3.1/` |
| Design Specification Revision 3.2 | Lịch sử, lưu trong `docs/history/V3.2/` |
| Design Specification Revision 3.3 | Đã viết xong bản nháp; chờ chủ dự án review |
| Kiến trúc không SQL, Redis, thu thập dữ liệu, AI, scheduler/retry, component, kế hoạch triển khai | Đã đặc tả trong Revision 3.3; chưa triển khai, chưa thử nghiệm |
| Quyết định D1 đến D4 | Đã duyệt 2026-12-31 |
| Quyết định D5 | Đã duyệt 2026-12-31, phương án A (CLI); chưa viết code |
| Chính sách nguồn dữ liệu cho AI | Bắt buộc, đã đặc tả; chưa kiểm chứng (G17) |
| Final Design Approval | **Chưa duyệt**, chờ chủ dự án |
| Kiểm chứng G1 đến G17 | Chưa mục nào hoàn tất; G8 không còn áp dụng |
| Coding | Chưa bắt đầu |

## 15. Hướng dẫn tiếp tục trong cuộc trò chuyện mới

Vai trò mong muốn của ChatGPT: **Senior Software Architect + Full-stack Developer + AI Engineer.**

Nguyên tắc:
- Trao đổi bằng tiếng Việt.
- Giải thích thực tế, có ví dụ.
- Ưu tiên chi phí thấp và kiến trúc đơn giản.
- Không tự ý thay đổi yêu cầu đã chốt.
- Tạo prompt chi tiết để Claude Code thực hiện từng công việc.
- Review kết quả Claude Code trước khi chuyển bước.
- Không coding khi tài liệu thiết kế chưa hoàn chỉnh.
- Không triển khai Live Score.
- Không tự giả định provider có dữ liệu; xác minh coverage và quota.
- Phân biệt dữ liệu chính thức, dự kiến và AI-generated analysis.

**Nhiệm vụ tiếp theo:**

1. Chủ dự án review đặc tả Revision 3.3 và các giả định trong `DESIGN_V3.1_OPEN_DECISIONS.md`.
2. Sau khi Revision 3.3 được duyệt bằng văn bản (Final Design Approval): phase 0, kiểm tra provider thật (coverage, quota, giờ reset, điều khoản). Không giữ lại code ứng dụng ở phase này.
3. Chủ dự án chốt ngân sách tổng dựa trên kết quả phase 0 (gate A0).
4. Trước dữ liệu thật ở phase 3: xác minh G15 và G16 (CLI). Trước phase 6: chốt danh sách nguồn web và giới hạn độ cũ của tin (G5, G17).

Không cần bàn lại D1 đến D5; các quyết định này đã chốt.

Chưa bắt đầu coding. Việc hoàn thành tài liệu không có nghĩa là thiết kế đã được duyệt.

## 16. Project Decision Log

| Ngày | Quyết định |
|---|---|
| 2026-12-29 | Chọn Professional Football Dashboard, Light/Dark, responsive 3/2/1 cột |
| 2026-12-29 | Chốt 7 giải đấu lớn châu Âu |
| 2026-12-29 | Chốt bộ chọn 7 ngày, hôm nay ở vị trí thứ 2 |
| 2026-12-29 | Trận đã diễn ra chỉ xem kết quả; click không mở chi tiết |
| 2026-12-29 | Trận chưa diễn ra mở phân tích trước trận |
| 2026-12-29 | Không triển khai Live Score |
| 2026-12-29 | Kết quả đồng bộ lúc 06:00 ngày tiếp theo (2026-12-31: bổ sung đối soát lúc 12:00) |
| 2026-12-29 | Dữ liệu trước trận kiểm tra mỗi giờ (`SUPERSEDED` 2026-12-31 bởi lịch cố định); AI chỉ chạy khi có thay đổi quan trọng (còn hiệu lực) |
| 2026-12-29 | Chuyển kiến trúc từ SQL sang Redis |
| 2026-12-30 | Quy mô thực tế khoảng 10 người dùng/ngày, chia sẻ riêng cho bạn bè |
| 2026-12-30 | Ưu tiên Vercel Hobby, Upstash Free, API-Football Free, RSS miễn phí |
| 2026-12-30 | Ngân sách mục tiêu $1–5/tháng, dự phòng $10/tháng; cần xác minh bằng thử nghiệm |
| 2026-12-31 | `SUPERSEDED` (bởi D3): Allowlist email, mỗi người một tài khoản |
| 2026-12-31 | Tin tức chỉ là đầu vào cho AI; không có mục tin tức cho người dùng |
| 2026-12-31 | `SUPERSEDED`: 4 lần chạy mỗi ngày lúc 06:00, 12:00, 17:00, 22:00 |
| 2026-12-31 | **Đúng 3 lần chạy mỗi ngày: `R06` 06:00, `R12` 12:00, `R18` 18:00.** Lý do: giảm request tới Football API. Thay thế lịch 4 lần/ngày |
| 2026-12-31 | **D1:** POC trước, chốt ngân sách tổng sau. Claude API tối đa $3/tháng, không dùng trước phase 6 |
| 2026-12-31 | **D2:** Được hiển thị prediction từ một nguồn ghi rõ tên, sau khi G14 đạt. AI không tự tạo xác suất thắng/hòa/thua |
| 2026-12-31 | **D3:** Không đăng nhập; chia sẻ bằng URL, không quảng bá. Thay thế allowlist email |
| 2026-12-31 | **D4:** Chủ dự án duyệt nhận định AI trong hai tuần đầu. Chỉ tự động xuất bản khi đủ điều kiện và chủ dự án duyệt rõ ràng. Giữ yêu cầu của gate A6: 30 trường hợp và chi phí đo được |
| 2026-12-31 | **D4, làm rõ:** 30 trường hợp của gate A6 là mẫu bắt buộc duy nhất; 14 ngày đầu duyệt mọi nhận định theo 6 tiêu chí; không tự động chuyển sang `AUTO` |
| 2026-12-31 | **D5, phương án A:** Chủ dự án vận hành bằng CLI trên máy cá nhân; không có trang hay API quản trị. Lý do: không thêm gì vào website công khai |
| 2026-12-31 | **Nguồn dữ liệu cho AI:** mọi phân tích phải dựa trên API đã duyệt và nguồn web đáng tin cậy, có thể truy vết; không dùng kiến thức có sẵn của mô hình thay dữ liệu |

### Quy tắc cập nhật history

Mỗi khi có quyết định mới, thêm một dòng vào Project Decision Log gồm ngày, quyết định và lý do nếu cần.

Khi thay đổi quyết định cũ, không xóa lịch sử. Thêm quyết định mới và đánh dấu quyết định trước là `SUPERSEDED` để giữ dấu vết thay đổi.
