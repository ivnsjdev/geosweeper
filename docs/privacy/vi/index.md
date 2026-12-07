# Chính sách quyền riêng tư của GeoSweeper

**Ngày có hiệu lực:** 7 tháng 12 năm 2026

**Cập nhật lần cuối:** 8 tháng 12 năm 2026

## Tóm tắt

GeoSweeper không thu thập, truyền đi, bán hay chia sẻ bất kỳ thông tin cá nhân nào. Mọi
bàn chơi bạn chơi, mọi cài đặt bạn chọn và mọi quốc gia bạn đã hoàn thành đều chỉ được
lưu trên thiết bị của bạn. Không có gì được gửi cho chúng tôi, và ngay từ đầu cũng không
có tài khoản nào để tạo. GeoSweeper chỉ kết nối tới bất cứ thứ gì trong ba trường hợp:
StoreKit liên lạc với Apple khi bạn mua hoặc khôi phục giao dịch mua, việc kiểm tra App
Store mỗi ngày một lần xem có phiên bản GeoSweeper mới hơn không, và các trang bạn chủ
động mở từ một liên kết trong ứng dụng (trang web này, App Store, hoặc các trang pháp lý
của chính Apple). Cả ba trường hợp đều được trình bày bên dưới, và không trường hợp nào
mang theo tiến trình của bạn hay bất kỳ mã định danh nào của bạn. Hai lời nhắc mà
GeoSweeper có thể gửi được lên lịch trên thiết bị của bạn và không bao giờ đi qua máy
chủ.

## Chúng tôi là ai

GeoSweeper do Ivan Cayabyab phát triển. Mọi câu hỏi về chính sách này hoặc về ứng dụng
có thể được gửi tới ivnsjdev@gmail.com.

## Ứng dụng lưu những gì, và lưu ở đâu

Mọi thứ dưới đây chỉ nằm trên thiết bị của bạn, ở một trong ba nơi: `UserDefaults` (các
giá trị cài đặt nhỏ), các tệp JSON trong thư mục Application Support riêng của ứng dụng,
hoặc các cơ sở dữ liệu SQLite cục bộ.

| Nội dung | Nơi lưu chính | Tự động gửi cho chúng tôi? |
|---|---|---|
| Cài đặt hiển thị — chủ đề bàn chơi, màu neon, hiệu ứng nổ, âm thanh vụ nổ, phép chiếu bản đồ (quả địa cầu hoặc phẳng), độ khó bản đồ (Normal hoặc Expert), độ khó Infinite Tower (Normal hoặc Expert), bật/tắt âm thanh và phản hồi xúc giác | `UserDefaults` | Không |
| Ngôn ngữ bạn đã chọn trong ứng dụng | `UserDefaults` | Không |
| Chế độ bạn chơi gần nhất, và những màn hình chào mừng và hướng dẫn cách chơi bạn đã xem | `UserDefaults` | Không |
| Quốc gia bạn bắt đầu gần nhất trên mỗi bản đồ, để lối tắt **Continue** có thể đưa bạn quay lại đó | `UserDefaults` | Không |
| Kích thước bàn chơi và độ khó bạn chọn gần nhất trong chế độ Classic | `UserDefaults` | Không |
| Tiến trình Reverse Minesweeper — những câu đố bạn đã mở, những câu đố bạn đã giải, và câu đố bạn mở gần nhất | `UserDefaults` | Không |
| Dữ liệu theo dõi lời mời đánh giá — những ngày GeoSweeper đã yêu cầu iOS hiển thị bảng đánh giá gốc, và cột mốc nào đã kích hoạt lần gần nhất | `UserDefaults` | Không |
| Dữ liệu theo dõi việc kiểm tra cập nhật — lần gần nhất GeoSweeper kiểm tra App Store, số phiên bản mới nhất nó thấy ở đó, và thông báo cập nhật nào bạn đã xem hoặc đã ẩn | `UserDefaults` | Không |
| Bộ đếm dùng thử miễn phí — bạn đã dùng bao nhiêu trong 5 quốc gia miễn phí trên bản đồ và 5 ván Classic miễn phí | `UserDefaults` | Không |
| Thành tích theo quốc gia — số trận thắng, số trận thua, thời gian tốt nhất và thời điểm mở khóa, cho mọi quốc gia bạn đã chơi, lưu riêng cho từng bản đồ | Hai tệp JSON trong thư mục Application Support của ứng dụng: `progress.json` cho Expert và `progress-normal.json` cho Normal | Không |
| Lịch sử chế độ Classic — kích thước bàn chơi, độ khó, số mìn, thời gian và kết quả thắng hay thua của mọi ván Classic đã kết thúc | Một tệp JSON (`Classic/history.json`) trong thư mục Application Support của ứng dụng | Không |
| Tiến trình Infinite Tower — hàng bạn đã đạt tới, khung nhìn đã lưu, và những hàng bạn đã vượt qua, lưu riêng cho từng tháp | Hai cơ sở dữ liệu SQLite cục bộ: `Tower/world.sqlite` cho Expert và `Tower/world-normal.sqlite` cho Normal | Không |
| Các lời nhắc bạn đã cho phép — hai thông báo được lên lịch mô tả bên dưới | Bộ lên lịch thông báo của chính iOS, trên thiết bị của bạn | Không |

Không dữ liệu nào trong số này được truyền đi, bán hoặc chia sẻ với bất kỳ ai, kể cả
chúng tôi. Lưu lượng của chính StoreKit, việc kiểm tra cập nhật và các liên kết bên
ngoài bạn chạm vào (tất cả đều được trình bày bên dưới) không mang theo bất kỳ dữ liệu
nào trong số đó. Bản sao lưu thiết bị iOS có thể bao gồm các tệp này như một phần của
việc sao lưu toàn bộ ứng dụng — bản sao lưu đó do bạn hoặc iOS khởi tạo, không bao giờ
do GeoSweeper, và nó ở lại bất cứ nơi nào bạn gửi nó tới (iCloud hoặc máy tính của bạn),
không phải chỗ chúng tôi.

## Không tài khoản, không đăng nhập, không đám mây

GeoSweeper không bao giờ hỏi tên, địa chỉ email, số điện thoại, ngày sinh hay bất kỳ
thông tin nhận dạng nào khác — không có gì để đăng nhập, vì không có tài khoản. Tiến
trình của bạn không đồng bộ qua iCloud, CloudKit hay bất kỳ dịch vụ nào khác: nó chỉ nằm
trên thiết bị bạn đang chơi. Chơi cùng một quốc gia trên thiết bị thứ hai thì ở đó sẽ
bắt đầu lại từ đầu, vì không có bản sao nào trên máy chủ ở bất cứ đâu để đồng bộ.

## Những gì cố ý không được lưu lại

Bàn chơi bạn đang chơi dở — mọi ô bạn đã mở, mọi lá cờ bạn đã cắm — chỉ được giữ trong
bộ nhớ khi bạn chơi. Điều này đúng trên bản đồ (Normal hoặc Expert), trong chế độ
Classic và trong Reverse Minesweeper, nơi các quả mìn bạn đã đặt trên một câu đố chưa
giải sẽ không được lưu. Đóng ứng dụng giữa ván thì bàn chơi đó sẽ mất; nó không bao giờ
được ghi vào bộ nhớ lưu trữ, và không có tính năng tự động lưu để tiếp tục một bàn chơi
chưa xong. Chỉ một ván *đã kết thúc* (thắng hoặc thua) mới cập nhật thành tích theo quốc
gia hoặc lịch sử Classic, và chỉ một câu đố đã được giải mới đánh dấu câu đố Reverse
Minesweeper đó là đã giải. Infinite Tower là ngoại lệ duy nhất, theo thiết kế: hàng bạn
đang ở được lưu sau mỗi nước đi, như đã mô tả ở trên.

## Điều duy nhất nghe như không phải cục bộ

Lần đầu bạn mở ứng dụng, bản đồ sẽ mở gần quốc gia của chính bạn — ngay trên quốc gia
đó, hoặc trên một quốc gia nhỏ ở gần, để bàn chơi đầu tiên được nhanh. Điều này đến từ
**cài đặt vùng** của thiết bị (quốc gia gắn với ngôn ngữ và vùng của bạn, cũng là quốc
gia mà iOS dùng để chọn bàn phím và lịch) — không phải từ GPS, Wi-Fi hay bất kỳ hình
thức theo dõi vị trí nào khác. GeoSweeper không yêu cầu quyền truy cập vị trí và không
thể đọc tọa độ của bạn ngay cả nếu muốn.

## Lời nhắc

Trên màn hình chào mừng ở lần đầu bạn mở GeoSweeper, iOS sẽ hỏi liệu ứng dụng có được
gửi thông báo cho bạn không. Đây là lần duy nhất GeoSweeper hỏi, và bạn có thể từ chối;
ứng dụng vẫn hoạt động y hệt dù bạn chọn thế nào. Nếu bạn cho phép, GeoSweeper lên lịch
tối đa hai lời nhắc: một lời nhắc ba ngày sau lần cuối bạn mở ứng dụng, và một lời nhắc
bảy ngày sau, mỗi lời nhắc được gửi lúc 19:00 theo giờ địa phương của bạn. Mỗi lần bạn
mở ứng dụng, cả hai đều được lùi lại, nên người nào vẫn tiếp tục chơi sẽ không bao giờ
thấy lời nhắc nào, và sau lời nhắc thứ hai thì không còn lời nhắc nào nữa.

Các lời nhắc là thông báo cục bộ: chúng được chính iOS lên lịch trên thiết bị của bạn,
không được gửi từ máy chủ, và GeoSweeper không có dịch vụ thông báo đẩy, không có mã
thông báo thiết bị (device token), và không có cách nào gửi cho bạn bất cứ thứ gì từ bên
ngoài ứng dụng. Nội dung của chúng là cố định — một lời mời ngắn quay lại bản đồ — và
không chứa số liệu tiến trình nào hay bất cứ nội dung quảng cáo nào. Bạn có thể tắt
chúng bất cứ lúc nào trong **Settings → Notifications → GeoSweeper** trên thiết bị; ứng
dụng sẽ không hỏi lại.

## Kiểm tra cập nhật

Tối đa mỗi ngày một lần, khi bạn mở GeoSweeper, ứng dụng hỏi dịch vụ tra cứu App Store
công khai của Apple (`itunes.apple.com/lookup`) xem phiên bản GeoSweeper nào hiện có
trên App Store. Yêu cầu này chỉ mang theo mã App Store ID của chính GeoSweeper, vốn
giống nhau với tất cả mọi người — không tài khoản, không mã định danh thiết bị, không
tiến trình, và không có gì về cách bạn chơi. Câu trả lời là một số phiên bản. Nếu phiên
bản đó mới hơn phiên bản bạn đang dùng, một dấu chấm sẽ xuất hiện trên nút Settings và
một thông báo trong Settings sẽ đưa ra liên kết tới trang của ứng dụng trên App Store.
Số phiên bản được giữ trên thiết bị của bạn, để thông báo có thể tự biến mất sau khi bạn
đã cập nhật.

Như với bất kỳ yêu cầu nào trên internet, máy chủ của Apple nhìn thấy địa chỉ IP của
thiết bị bạn khi trả lời. Việc đó do Apple xử lý theo [Chính sách quyền riêng tư của
Apple](https://www.apple.com/legal/privacy/), không phải chúng tôi: GeoSweeper không bao
giờ nhận địa chỉ IP của bạn, và chúng tôi không có máy chủ nào để yêu cầu đó gửi tới.
Nếu việc kiểm tra thất bại, chẳng hạn vì bạn đang ngoại tuyến, thì không có gì xảy ra và
ứng dụng sẽ thử lại sau.

## Quyền truy cập

Quyền duy nhất GeoSweeper từng yêu cầu là quyền gửi thông báo, cho hai lời nhắc mô tả ở
trên. Ứng dụng không bao giờ yêu cầu camera, thư viện ảnh, micrô, vị trí, danh bạ, lịch,
dữ liệu sức khỏe hay dữ liệu chuyển động. Điều này khớp với tệp `Info.plist` của ứng
dụng: trong đó không có một mục mô tả mục đích sử dụng nào, vì quyền thông báo không cần
đến mục nào như vậy.

## Mua hàng

GeoSweeper được tải về miễn phí, và mỗi chế độ trong bốn chế độ có bản dùng thử miễn phí
riêng. 5 quốc gia đầu tiên của bạn — trên bản đồ nào cũng được, bậc nào cũng được, kể
cả Beginner — được chơi miễn phí, và khi bạn đã chơi một quốc gia thì quốc gia đó có thể
chơi lại mãi mãi, trên cả hai bản đồ, kể cả sau khi đã dùng hết lượt dùng thử. Chế độ
Classic cho bạn 5 ván miễn phí theo cách tương tự. Infinite Tower miễn phí tới hàng 5,
trên cả tháp Normal lẫn tháp Expert. Reverse Minesweeper cho phép bạn mở miễn phí 2 câu
đố khác nhau, và bất kỳ câu đố nào bạn đã mở đều có thể chơi lại mãi mãi. Vượt quá những
mức đó, có bốn giao dịch mua độc lập và một gói, tất cả đều là mua một lần, không tiêu
hao, được cung cấp qua StoreKit của Apple và hoàn toàn do Apple xử lý:

- **All Countries** — mở khóa vĩnh viễn toàn bộ 204 quốc gia trên cả bản đồ Normal lẫn
  bản đồ Expert.
- **Classic Lifetime** — mở khóa vĩnh viễn số ván Classic không giới hạn sau khi bạn đã
  dùng hết 5 ván miễn phí.
- **Infinite Tower Lifetime** — mở khóa vĩnh viễn việc leo vượt quá hàng 5 trên cả hai
  tháp.
- **Unlock Reverse** — mở khóa vĩnh viễn một câu đố Reverse Minesweeper cho mọi quốc
  gia.
- **Unlock Everything** — một giao dịch mua duy nhất cấp cả bốn mục trên cùng lúc. Gói
  này chỉ được cung cấp khi bạn chưa sở hữu mục nào trong bốn mục đó.

Không mục nào trong số này tự gia hạn, và GeoSweeper không cung cấp bất kỳ gói đăng ký
nào.

Apple, chứ không phải GeoSweeper, xử lý mọi khoản thanh toán. Chúng tôi không bao giờ
nhìn thấy số thẻ, địa chỉ thanh toán hay thông tin đăng nhập Tài khoản Apple nào —
StoreKit chỉ cho ứng dụng biết những gì cần thiết để hiển thị màn hình mua và cấp quyền
truy cập: giá cần hiển thị, và hiện bạn có sở hữu từng mục hay không. Những câu trả lời
đó ở lại trên thiết bị của bạn; GeoSweeper không vận hành máy chủ mua hàng riêng và
không có nơi nào để gửi chúng đến. Khôi phục giao dịch mua sẽ yêu cầu Apple xác nhận lại
những gì Tài khoản Apple của bạn sở hữu và áp dụng câu trả lời trên thiết bị — việc này
không tạo ra hay truyền đi bất kỳ bản ghi mới nào.

Xem thêm các tài liệu của Apple: [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/), và [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), là những văn
bản điều chỉnh chính giao dịch mua.

## Liên lạc hỗ trợ

Nếu bạn gửi email tới ivnsjdev@gmail.com, chúng tôi sẽ nhận được địa chỉ email của bạn,
những gì bạn viết, và mọi tệp đính kèm bạn chọn thêm vào. Chúng tôi chỉ dùng chúng để
trả lời bạn và khắc phục vấn đề bạn đã viết thư về — cơ sở pháp lý của chúng tôi là lợi
ích chính đáng trong việc phản hồi những người liên hệ với chúng tôi. Hộp thư đó là một
tài khoản Gmail thông thường, do Google LLC xử lý theo [Chính sách quyền riêng tư của
Google](https://policies.google.com/privacy), và được lưu trữ trên hạ tầng có thể nằm
ngoài quốc gia của bạn, đó là lý do việc chuyển dữ liệu này được công bố ở đây. Chúng
tôi giữ email hỗ trợ tối đa 24 tháng rồi xóa; bạn có thể yêu cầu chúng tôi xóa một email
cụ thể sớm hơn bất cứ lúc nào bằng cách viết thư tới cùng địa chỉ đó.

## Liên kết bên ngoài

Các màn hình mua của GeoSweeper liên kết tới chính sách quyền riêng tư của trang web này
và tới Standard EULA của Apple. Settings có thể liên kết tới trang viết đánh giá trên
App Store và, khi có bản cập nhật, tới trang của GeoSweeper trên App Store. Không có dữ
liệu người dùng hay mã định danh riêng của ứng dụng nào được gắn vào bất kỳ liên kết nào
trong số này — chúng là các URL thông thường, giống nhau với mọi người.

## Không có gì để đặt cược

GeoSweeper không có tiền tệ trong ứng dụng, không có vật phẩm ngẫu nhiên, không có rút
thăm trúng thưởng, và không có tính năng nào mà kết quả được đem ra đặt cược. Mỗi giao
dịch mua là một mức giá cố định, được công bố, cho quyền truy cập vĩnh viễn vào nội
dung; không có gì có thể thắng, thua hay đánh bạc.

## Những điều chúng tôi KHÔNG làm

- Không có phân tích, báo cáo sự cố hay đo lường từ xa dưới bất kỳ hình thức nào
- Không có quảng cáo, không có mạng quảng cáo, và không có mã định danh quảng cáo
- Không theo dõi giữa các ứng dụng hay giữa các trang web, và không có nhà môi giới dữ
  liệu
- Không có tài khoản, không đăng nhập, không mật khẩu
- Không có máy chủ thông báo đẩy — hai lời nhắc được lên lịch trên thiết bị của bạn
- Không có camera, thư viện ảnh, micrô, danh bạ, vị trí chính xác hay gần đúng, hoặc dữ
  liệu sức khỏe
- Không huấn luyện mô hình học máy bằng dữ liệu của bạn
- Không có SDK bên thứ ba dưới bất kỳ hình thức nào — mã duy nhất trong ứng dụng này là
  mã của chính chúng tôi

Điều này khớp với nhãn **Data Not Collected (Không thu thập dữ liệu)** mà GeoSweeper
mang trên App Store.

## Lưu giữ và xóa dữ liệu

Xóa ứng dụng sẽ xóa mọi tệp mà ứng dụng đã lưu trên thiết bị của bạn — cài đặt, thành
tích theo quốc gia trên cả hai bản đồ, lịch sử Classic, tiến trình Reverse Minesweeper,
và tiến trình leo của cả hai tháp Infinite Tower — và hủy mọi lời nhắc vẫn còn được lên
lịch, ngay lập tức và hoàn toàn, vì chưa bao giờ có bản sao nào trên máy chủ để chúng
tôi giữ lại hay xóa ở phía mình. Một bản sao lưu thiết bị trên iCloud được tạo trước khi
xóa có thể vẫn chứa một bản sao; bản sao lưu đó hoàn toàn nằm trong tầm kiểm soát của
bạn qua **Settings → your name → iCloud → Manage Account Storage** trên thiết bị. Email
hỗ trợ được lưu giữ và xóa riêng, như đã mô tả ở trên.

## Quyền của bạn

Vì GeoSweeper không giữ bản sao nào của dữ liệu trong ứng dụng của bạn, các quyền truy
cập, chỉnh sửa, xuất và xóa mà GDPR, UK GDPR và CCPA/CPRA mô tả là những quyền bạn vốn
đã trực tiếp thực hiện, trên chính thiết bị của mình — ở đây không có bản ghi nào để
chúng tôi cung cấp hay xóa thay bạn. Nơi duy nhất chúng tôi thực sự giữ một thứ gì đó là
email hỗ trợ bạn đã gửi cho chúng tôi, và bạn có thể yêu cầu xem, sửa hoặc xóa email đó
bất cứ lúc nào bằng cách viết thư tới ivnsjdev@gmail.com. Chúng tôi không bán hay chia
sẻ thông tin cá nhân cho quảng cáo hành vi xuyên ngữ cảnh, và chưa bao giờ làm vậy. Nếu
bạn cho rằng chúng tôi đã xử lý sai dữ liệu của bạn, bạn có quyền khiếu nại với cơ quan
bảo vệ dữ liệu tại nơi bạn sống.

## Trẻ em

GeoSweeper có mức xếp hạng độ tuổi phù hợp với khán giả phổ thông và không nhắm riêng
tới trẻ em. Chúng tôi không cố ý thu thập thông tin cá nhân từ bất kỳ ai, kể cả trẻ em
dưới 13 tuổi, và trong ứng dụng không có gì có thể làm điều đó — không trò chuyện, không
chia sẻ, không tính năng mạng xã hội, không quảng cáo, và không có tài khoản nào để bên
thứ ba qua đó tiếp cận trẻ em.

## Thay đổi đối với chính sách này

Nếu chính sách này thay đổi, ngày ở đầu trang sẽ thay đổi theo, và một thay đổi quan
trọng về những gì GeoSweeper làm với dữ liệu cũng sẽ được ghi chú trong ghi chú phát
hành của bản cập nhật đó.

Bản cập nhật ngày 7 tháng 12 năm 2026 bổ sung hai lời nhắc tùy chọn và việc kiểm tra cập
nhật mỗi ngày một lần, đồng thời đề cập tới Reverse Minesweeper, tháp Normal và tháp
Expert, và gói Unlock Everything.

## Liên hệ

ivnsjdev@gmail.com
