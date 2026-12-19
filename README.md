# Sango7 Việt hóa & công cụ Windows

Các bản phát hành dành cho người chơi **Tam Quốc Quần Anh Truyện VII (Sango7)** phiên bản 1.2.2.0 tiếng Trung phồn thể trên Windows.

## Tải về

[Tải bản phát hành mới nhất](https://github.com/phatnt93/sango7-tools/releases/latest)

| Tệp trong bản phát hành | Công dụng |
| --- | --- |
| `Sango7-Viet-Hoa-*.zip` | Bản Việt hóa tiếng Việt không dấu (thư mục `Setting/` + hướng dẫn) |
| `Sango7-Save-Editor-Setup-*.exe` | Bộ cài Save Editor |
| `Sango7-Save-Editor-*-portable.exe` | Save Editor chạy trực tiếp |
| `Sango7-Mod-Game-Setup-*.exe` | Bộ cài Mod Game |
| `Sango7-Mod-Game-*-portable.exe` | Mod Game chạy trực tiếp |
| `SHA256SUMS.txt` | Mã SHA-256 để kiểm tra các tệp tải về |

Chọn bản Setup hoặc portable cho mỗi công cụ tùy cách sử dụng.

## Cài Việt hóa

1. Thoát Sango7 và giải nén gói ZIP.
2. Mở thư mục cài game (nơi chứa `Sango7.exe`; với Steam: **Library → Sango7 → Manage → Browse local files**).
3. Nếu trong thư mục game đã có `Setting\`, nên sao lưu trước 3 file gốc (nếu có): `SystemText.ini`, `TermText.ini`, `GossipText.ini`.
4. Copy thư mục `Setting` trong gói giải nén dán vào thư mục cài game (hoặc copy 3 file `.ini` bên trong dán vào `<thư mục game>\Setting\`), chọn ghi đè khi được hỏi. **Không cần chạy script và không chỉnh sửa `Sango7.exe`.**
5. Mở lại game. Để gỡ Việt hóa, thoát game rồi chép lại 3 file gốc đã sao lưu (hoặc chạy **Verify integrity of game files** trên Steam).

Gói Việt hóa dịch menu, tên riêng, vật phẩm, kỹ năng, mô tả, hội thoại và thông báo trong game (bằng tiếng Việt không dấu phù hợp với font có sẵn). Một số chuỗi cố định nằm trực tiếp trong `Sango7.exe` được giữ nguyên gốc để không động tới tệp thực thi.

## Save Editor

Công cụ đọc, so sánh, kiểm tra và chỉnh sửa bản lưu `.sav`. Có thể chỉnh tướng, kỹ năng, trang bị, thành trì, quân đoàn và dữ liệu liên quan. Chọn thư mục game hoặc thư mục Save khi mở ứng dụng; kiểm tra danh sách thay đổi trước khi ghi và giữ bản khôi phục được ứng dụng tạo khi sửa.

![Save Editor - Danh sách tướng và lọc nâng cao](screenshots/save-editor-generals.png)

| Chỉnh trang bị & chỉ số | Kỹ năng & đặc tính |
| --- | --- |
| ![Save Editor - Thông tin tướng](screenshots/save-editor-inspector.png) | ![Save Editor - Kỹ năng và đặc tính](screenshots/save-editor-skills.png) |

## Mod Game

Công cụ chỉnh cấu hình game `Setting/*.ini`, tra cứu dữ liệu, vật phẩm, cửa hàng, kỹ năng, công thức rèn, chức quan, binh chủng và kịch bản. Hỗ trợ bản nháp, profile, xem trước, áp dụng và hoàn nguyên. Hãy đóng game khi áp dụng cấu hình.

![Mod Game - Kỹ năng khởi đầu của tướng](screenshots/mod-game-defskill.png)

| Thông số kỹ năng (`BFMagic.ini`) | Tra cứu cửa hàng (`CitySellItem.ini`) |
| --- | --- |
| ![Mod Game - Thông số kỹ năng](screenshots/mod-game-skill-params.png) | ![Mod Game - Tra cứu cửa hàng](screenshots/mod-game-market.png) |

## Tướng có kỹ năng đặc biệt

Danh sách 44 tướng sở hữu tất sát kỹ độc quyền (專屬必殺技) theo dữ liệu game gốc. Mức độ thông thạo vũ khí yêu cầu để mở khóa cấp 1/2/3 mặc định là `210, 210, 210` cho tất cả các tướng trong danh sách.

| ID | Tướng | Kỹ năng đặc biệt | Mô tả |
| ---: | --- | --- | --- |
| 16 | Đại Kiều (大喬) | Huyễn vũ diễm quang (幻舞艷光) | Quạt múa ánh hoa chói mắt, khiến nhiều địch binh mất trí, quay lại phục vụ quân ta. |
| 17 | Tiểu Kiều (小喬) | Hoa ảnh toàn lam (花影旋嵐) | Binh khí trong tay xoay như bay, lốc xoáy kéo theo hoa rơi rực rỡ, trông mềm mại mà thật cực sắc bén. |
| 32 | Thái Sử Từ (太史慈) | Đoạn thiên trường hồng (斷天長虹) | Vung mạnh trường thương, dẫn luồng khí bùng nổ, cùng lúc tập sát địch cả phía trước lẫn phía sau. |
| 43 | Văn Xú (文醜) | Giải trãi cuồng hao (獬豸狂哮) | Ngưng tụ đấu khí gầm vang chân trời, thanh thế kinh thiên động địa, thấp thoáng hiện hình Giải Trãi. |
| 92 | Tư Mã Ý (司馬懿) | Diệt hồn mang (滅魂芒) | Tiện tay phất quạt, vô số hắc quang tà mang bay ra, truy hồn đoạt phách, diệt địch mọi thời. |
| 96 | Cam Ninh (甘寧) | Cẩm phàm thiên lãng (錦帆天浪) | Lưỡi đao trong tay múa liên hồi, lưỡi nước sắc bén như sóng phá không bay đi, địch tránh không kịp không chết cũng bị thương. |
| 151 | Lã Bố (呂布) | Thí quỷ thần (弒鬼神) | Khí xuyên trường thương, xoay đâm mạnh nhanh như chớp, thế uy mãnh, tưởng như giết cả quỷ thần. |
| 160 | Lã Mông (呂蒙) | Xuyên lãng cuồng triều (川浪狂潮) | Đập mạnh xuống đất, khiến mạch nước phá đất cuộn trào, thế như sóng thần ngút trời. |
| 192 | Điển Vi (典韋) | Vạn quân phá (萬鈞破) | Dùng sức vạn cân đâm mạnh xuống đất, khiến vô số luồng khí phá đất nổ tung, tập sát địch xung quanh. |
| 200 | Chu Du (周瑜) | Phá lãng thiên nhận (破浪千刃) | Lưỡi đao trong tay xé gió chém nhanh, khí nhận lập tức một hóa nghìn, rít gào bay đi. |
| 218 | Khương Duy (姜維) | Lược ảnh lưu quang (掠影流光) | Nâng đấu khí, hóa ra bốn ánh vàng, tập sát địch bốn phương. |
| 247 | Hạ Hầu Đôn (夏侯惇) | Bôn lôi thương (奔雷槍) | Khí xuyên trường thương, vung cực nhanh, dẫn uy lôi đình phích lịch. |
| 256 | Tôn Nhân (孫仁) | Điệp quang trảm vũ (蝶光斬舞) | Võ tướng cuồng bạo chém loạn, sát khí hóa thành bướm tím chói mắt truy kích địch, chiêu thức vừa hoa mỹ vừa hào hùng. |
| 273 | Tôn Sách (孫策) | Bá vương liệt thương (霸王烈槍) | Hai tay xoay thương cực nhanh, bắn ra vô số nhuệ khí, một thương đâm tới, mũi đấu khí bá đạo không thể cản. |
| 279 | Tôn Quyền (孫權) | Kinh đào nộ trảm (驚濤怒斬) | Hóa khí thành nhận, bổ cuồng mãnh, thế như sóng kinh ba hải, địch bốn phương không chỗ tránh. |
| 322 | Mã Siêu (馬超) | Hoàng sa loạn trảm (黃沙亂斬) | Trường thương trong tay múa cuồng qua lại, cuốn cát vàng lưỡi gió đầy trời, địch binh bị cuốn vào lập tức tan xương nát thịt. |
| 349 | Trương Giác (張角) | Hoàng thiên uy lâm (黃天威臨) | Chỉ vũ khí lên trời, Hoàng thiên yêu lôi lập tức oanh xuống. |
| 359 | Trương Cáp (張郃) | Hám nhạc kích (撼嶽擊) | Dùng binh khí đập mạnh mặt đất, gây sóng xung kích chấn động quét sạch địch. |
| 360 | Trương Phi (張飛) | Hắc phong thiên sát (黑風天煞) | Chiến ý cuồng bạo hóa thành hắc khí hung sát cuốn khắp bốn phía, địch bị vướng không chết cũng bị thương. |
| 381 | Trương Liêu (張遼) | Nham thiết toái (岩鐵碎) | Nâng đấu khí, bổ mạnh một nhát, khiến vỡ đất chấn động, địch khó lòng sống sót. |
| 415 | Tào Tháo (曹操) | Nghịch ngã tất sát (逆我必殺) | Ngưng tụ sát khí vào kiếm trong tay, chém ngang bá đạo tàn ác, diệt sạch địch trước mắt. |
| 432 | Hứa Chử (許褚) | Mãnh hổ khiếu (猛虎嘯) | Ngưng tụ sát khí hung bạo, ngửa mặt hét dài, thấp thoáng hiện hình mãnh hổ. |
| 441 | Quách Gia (郭嘉) | Nhất kiếm kinh hồng (一劍驚虹) | Ngưng tụ kiếm khí vô song vào một điểm rồi phóng ra, địch trên đường đi đều tan tác. |
| 447 | Trần Cung (陳宮) | Nhất đao tuyệt không (一刀絕空) | Ngưng tụ đao khí vô song vào một điểm rồi phóng ra, địch trên đường đi đều tan tác. |
| 486 | Điêu Thuyền (貂蟬) | Tuyệt đại phong hoa (絕代風華) | Tuyệt kỹ hoa lệ rực rỡ, ánh sáng bảy sắc bắn ra, địch chạm vào không chết cũng hóa ngây. |
| 493 | Hoàng Trung (黃忠) | Tiễn lưu tinh (箭流星) | Khí ngưng cung nỏ, phóng mạnh ra, mưa tên sao băng lập tức phá không bay đi. |
| 518 | Đổng Trác (董卓) | Vô đạo phong ma (無道瘋魔) | Ý chí khát máu tàn ác hóa thành yêu hình thật, ăn hồn đoạt mệnh, hung tà vô cùng. |
| 561 | Triệu Vân (趙雲) | Ngân long nghịch lân thương (銀龍逆鱗槍) | Hai tay xoay thương, múa ra ánh bạc hình rồng, thuận thế đâm tới, như ngân long bay lượn, thần uy lừng lẫy. |
| 579 | Lưu Bị (劉備) | Nhân giả vô địch (仁者無敵) | Mang ý chí sát sinh cứu dân, cầm kiếm lăng không chém loạn, vô số kiếm khí quét khắp bốn phương tám hướng, địch không thể tránh. |
| 624 | Gia Cát Lượng (諸葛亮) | Ngọa long khiếu thiên (臥龍嘯天) | Vận dụng sức Thiên cương, dẫn long khí địa mạch xông thẳng chín tầng mây, uy lực lớn đến mức nứt đất ba phần. |
| 686 | Ngụy Diên (魏延) | Tham lang hào (貪狼嗥) | Hung sát chi khí dâng cao hóa thành bóng sói lao ra, nuốt chửng vô số địch trước mắt. |
| 690 | Bàng Thống (龐統) | Phụng vũ tập (鳳羽襲) | Nhẹ phất quạt lông, thả lông lửa dày đặc, trông yếu ớt mà thật đuổi theo gây thương, biến vô số địch thành than. |
| 697 | Quan Vũ (關羽) | Thanh long nộ (青龍怒) | Đấu chí sục sôi thăng hoa thành lưỡi đao khổng lồ, bổ mạnh về trước, uy thế như xé trời nứt đất. |
| 700 | Quan Phụng (關鳳) | Hỏa phụng thiên tường (火鳳天翔) | Thăng hoa đấu khí bốc cháy, xoay theo binh khí bắn vút ra, thấp thoáng hiện hình phượng lửa dang cánh. |
| 764 | Mạnh Hoạch (孟獲) | Thú vương bào hống (獸王咆吼) | Sát khí hoang dã trong lòng ngưng thành hình trăm thú lao đi, dùng nanh vuốt tập sát địch. |
| 765 | Chúc Dung Phu Nhân (祝融夫人) | Sí vũ viêm lưu (熾雨炎流) | Ngưng tụ khí lửa nóng, hai tay xoay thương, luồng khí nóng bỏng tỏa khắp nơi như mưa lửa từ trời rơi xuống. |
| 831 | Ti Di Hô (卑彌呼) | Bát kỳ nha (八歧牙) | Lối kiếm chém nhanh, tám đạo kiếm quang sắc bén bay ra, tựa hình ma thú trong truyền thuyết Oa Quốc. |
| 880 | Hoàng Nguyệt Anh (黃月英) | Lôi hỏa thần súng (雷火神銃) | Lấy kỳ khí huyền diệu Lôi hỏa thần súng, pháo kích địch trước mắt. |
| 1209 | Bá Vương Hạng Vũ (霸王項羽) | Tử lôi diệt ngục (紫雷滅獄) | Phóng cầu sét mang sức hủy diệt, đánh chết sạch địch binh xung quanh. |
| 1255 | Phạm Tăng (范增) | Yêu hồn xung tiêu (妖魂沖霄) | Dẫn yêu khí Cửu U xông thẳng lên trời, giết sạch địch binh xung quanh. |
| 1295 | Trương Lương (張良) | Thánh cực luân (聖極輪) | Hóa kiếm khí thành vòng sáng thất bảo tản ra, kẻ trúng chiêu không chết cũng bị thương. |
| 1678 | Lã Trĩ (呂雉) | Cực quang liệt diễm (極光烈焰) | Ngưng tụ khí lửa nóng, gây lửa trắng nóng xoáy tốc độ cao, thiêu rụi vô số địch binh. |
| 1682 | Tiêu Hà (蕭何) | Tử vi quyết (紫微決) | Dẫn sức Tử Vi Thất Tinh tạo đạn sáng thật tập kích quân địch. |
| 1683 | Ngu Cơ (虞姬) | Âm hồn phệ cốt (陰魂噬骨) | Gọi yêu khí Cửu U, câu hồn nuốt phách địch xung quanh, khiến chúng không thể siêu sinh. |

## Kỹ năng kết hợp đặc biệt của các tướng

Danh sách 27 hợp thể kỹ (合體技) riêng theo tướng có tiêu hao `MP > 0` theo dữ liệu game gốc. Các tướng được liệt kê trong mỗi kỹ năng cần cùng tham chiến để thi triển (thông số `MP`, `Cấp`, `Uy lực` lấy từ `Setting/BFMagic.ini`).

| Kỹ năng kết hợp | Tướng yêu cầu | MP | Cấp | Uy lực | Mô tả |
| --- | --- | ---: | ---: | ---: | --- |
| Hỏa phụng triển dực (火鳳展翼) | Tôn Sách, Đại Kiều | 25 | 10 | 15 | Thăng hoa sát khí võ tướng, hóa thành phượng lửa thật bay lượn, tập sát mọi địch trước mặt. |
| Thần hoàng diệt thế (神凰滅世) | Tôn Sách, Đại Kiều | 45 | 18 | 30 | Thăng hoa sát khí võ tướng, hóa thành phượng lửa thật bay lượn, tập sát địch trước mặt; dùng uy diệt thế biến vô số địch quân thành than. |
| Thanh lam tuyệt kiếm (青嵐絕劍) | Chu Du, Tiểu Kiều | 25 | 10 | 15 | Ngưng tụ sát khí rồi phóng ra vô tận kiếm khí chém giết địch. |
| Hoa lam tuyệt kiếm (花嵐絕劍) | Chu Du, Tiểu Kiều | 45 | 18 | 30 | Ngưng tụ sát khí, phóng vô tận kiếm khí, rồi cuốn bão hoa phóng tiếp vô số kiếm khí chém giết địch. |
| Quỷ thần liệt kích (鬼神烈戟) | Lã Bố, Điêu Thuyền | 35 | 10 | 50 | Thăng hoa đấu khí trong người thành hình Phương thiên họa kích khổng lồ đánh mạnh vào địch, và thả vô số bướm màu truy hồn đoạt phách. |
| Bát quái thần pháo (八卦火神砲) | Gia Cát Lượng, Hoàng Nguyệt Anh | 30 | 17 | 30 | Gọi bốn Bát quái pháo, dùng sức Ngũ hành Bát quái tập kích địch binh. |
| Bát quái diệt pháo (八卦滅元炮) | Gia Cát Lượng, Hoàng Nguyệt Anh | 40 | 14 | 40 | Gọi bốn Bát quái pháo, dùng sức Ngũ hành Bát quái tấn công hủy diệt địch binh. |
| Viêm ma phá địa (炎魔破地) | Mạnh Hoạch, Chúc Dung Phu Nhân | 25 | 10 | 25 | Gọi Viêm ma dưới lòng đất, dùng lửa dữ thiêu đốt quân địch. |
| Hỏa thần diệt thế (火神滅世) | Mạnh Hoạch, Chúc Dung Phu Nhân | 45 | 18 | 40 | Gọi Viêm ma dưới lòng đất, dùng tường lửa dữ thiêu đốt quân địch. |
| Thiên kiếm kinh lôi (天劍驚雷) | Cao Tổ Lưu Bang, Lã Trĩ | 50 | 18 | 45 | Gọi Thiên tử thánh kiếm rơi vào trận địch, cùng lúc gọi thiên lôi oanh kích, uy lực hủy thiên diệt địa. |
| Ma đao diệt hồn (魔刀滅魂) | Bá Vương Hạng Vũ, Ngu Cơ | 50 | 18 | 45 | Dùng ma đao Địa ngục Bá vương bay xoay chém giết, cuốn bão âm hồn nuốt giết quân địch. |
| Trung nghĩa ngạo thế (忠義傲世) | Trương Phi, Lưu Bị, Quan Vũ | 15 | 15 | 30 | Dùng lòng trung nghĩa Kết nghĩa vườn đào, dẫn long khí địa mạch xung kích quân địch. |
| Nhân nghĩa tề thiên (仁義齊天) | Trương Phi, Lưu Bị, Quan Vũ | 35 | 20 | 40 | Dùng lòng trung nghĩa Kết nghĩa vườn đào, dẫn long khí địa mạch cùng kiếm khí sấm sét xung kích quân địch. |
| Hắc giao nộ phiên (黑蛟怒翻) | Chu Thái, Tôn Quyền | 25 | 14 | 25 | Gọi Hắc giao ẩn trong mạch nước, dẫn sức mạch nước đánh sập quân địch. |
| Cộng công bá hải (共工霸海) | Chu Thái, Tôn Quyền | 45 | 28 | 40 | Gọi Thủy thần Cộng Công, dùng vô số cột nước phá đất và đạn nước sao băng tập kích địch. |
| Bách kiếm tuyệt tung (百劍絕蹤) | Chu Du, Tôn Sách | 35 | 20 | 40 | Phát kiếm khí tám phương, chém giết mọi địch trên đường đi và nhắm thẳng tướng địch, gây sát thương nặng. |
| Bôn lôi tập điện (奔雷襲電) | Hạ Hầu Đôn, Hạ Hầu Uyên | 25 | 10 | 25 | Hội tụ uy lôi đình tám phương, hóa thành đôi thương sấm sét thật xung kích quân địch. |
| Thiên lôi cức điện (天雷殛電) | Hạ Hầu Đôn, Hạ Hầu Uyên | 45 | 20 | 35 | Hội tụ uy lôi đình tám phương, hóa thành đôi thương sấm sét thật, và gây bão sấm sét xung kích quân địch. |
| Thanh long lang nha (青龍天狼牙) | Trương Liêu, Quan Vũ | 25 | 20 | 40 | Thăng hoa đấu khí thành Thanh long đao và Thiên lang đao khổng lồ bổ xuống địch, kẻ nào cản đường cũng tan tác. |
| Diễm tuyệt thế gian (艷絕眾生) | Đại Kiều, Tiểu Kiều | 35 | 15 | 30 | Nhan sắc tuyệt thế khuynh quốc khuynh thành, làm nghiêng ngả chúng sinh, khiến họ phục vụ bên ta. |
| Kỳ nhương bí nghi (祈攘祕儀) | Gia Cát Lượng, Bàng Thống | 75 | 18 | — | Dùng thuật Bát môn độn giáp tăng mạnh sức chiến quân ta. |
| Hổ khiếu diệt quân (虎嘯滅軍) | Hoàng Trung, Triệu Vân, Mã Siêu, Trương Phi, Quan Vũ | 15 | 22 | 65 | Ngũ hổ tướng cùng ngưng tụ sát khí, hóa thành mãnh hổ tập kích quân địch, uy lực chấn động trời đất. |
| Ngũ hổ phá cực (五虎破極) | Hoàng Trung, Triệu Vân, Mã Siêu, Trương Phi, Quan Vũ | 20 | 22 | 65 | Ngũ hổ tướng cùng ngưng tụ sát khí, hóa thành mãnh hổ tập kích quân địch, uy lực chấn động trời đất. |
| Bát trận hồi thiên (八陣回天) | Gia Cát Lượng, Khương Duy | 30 | 10 | 25 | Dùng thuật Bát môn độn giáp hồi HP mọi tướng ta, cùng lúc làm mọi địch quân đứng im. |
| Bát cực quy nguyên (八極歸元) | Gia Cát Lượng, Khương Duy | 45 | 18 | 50 | Dùng thuật Bát môn độn giáp hồi mạnh HP mọi tướng ta, cùng lúc làm mọi địch quân đứng im. |
| Tử cái đằng long (紫蓋騰龍) | Chân Mật, Tào Phi | 35 | 18 | 30 | Gọi Tử Long hộ vệ chân long thiên tử, dùng long khí vô tận tập kích quân địch. |
| Long phụng thiên vũ (龍鳳天舞) | Tôn Nhân, Lưu Bị | 35 | 10 | 45 | Phát động đế khí chân long và uy phượng lửa bay lượn, tiêu diệt mọi quân bất nghĩa phía trước. |

## Góp ý hoặc báo lỗi

Mở một [issue tại đây](https://github.com/phatnt93/sango7-tools/issues/new) kèm phiên bản game, phiên bản công cụ, thao tác gặp lỗi và thông báo lỗi. Khi báo lỗi liên quan đến bản lưu, chỉ chia sẻ dữ liệu bạn muốn công khai.
