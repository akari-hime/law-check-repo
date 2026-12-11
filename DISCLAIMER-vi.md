# Tuyên bố miễn trừ trách nhiệm về an toàn thông tin, an ninh mạng, lỗ hổng bảo mật và mã độc

- Nội dung trong repository này (bao gồm checklist đánh giá bảo mật, rules file, signatures, YARA rules, Sigma rules, IOC (Indicators of Compromise), scripts, mã nguồn công cụ phân tích, mã độc mẫu, malware samples, PoC (Proof of Concept), exploit samples, báo cáo phân tích và tài liệu kỹ thuật) được tổng hợp hoặc phát triển từ các nguồn công khai, tài liệu nghiên cứu, tiêu chuẩn kỹ thuật, cơ sở dữ liệu an ninh mạng và các công trình nghiên cứu bảo mật. Nội dung phục vụ mục đích nghiên cứu, học tập, phân tích, phát hiện, phòng chống và nâng cao năng lực bảo vệ hệ thống thông tin. Đây **không phải** là dịch vụ kiểm toán an toàn thông tin, tư vấn ứng cứu sự cố chuyên nghiệp hoặc chứng nhận bảo mật.

- Các lĩnh vực được đề cập trong repository bao gồm nhưng không giới hạn:
  - **Cybersecurity & Information Security:** An ninh mạng, bảo mật hệ thống, bảo mật hạ tầng và bảo vệ dữ liệu.
  - **Vulnerability Research & Assessment:** Nghiên cứu, phát hiện, phân tích và đánh giá lỗ hổng bảo mật.
  - **Penetration Testing & Exploit Research:** Kiểm thử xâm nhập, nghiên cứu khai thác lỗ hổng và đánh giá khả năng phòng thủ.
  - **Malware Analysis & Reverse Engineering:** Phân tích mã độc, dịch ngược, phân tích hành vi và nghiên cứu kỹ thuật hoạt động của malware.
  - **Malware Detection & Classification:** Phát hiện, nhận diện, phân loại và đánh giá các họ mã độc.
  - **Threat Intelligence:** Thu thập, phân tích và chia sẻ thông tin tình báo mối đe dọa.
  - **Digital Forensics & Incident Response (DFIR):** Điều tra số, phân tích dấu vết số, phát hiện xâm nhập và ứng cứu sự cố.
  - **Detection Engineering:** Xây dựng, kiểm thử và tối ưu các quy tắc phát hiện mối đe dọa.
  - **Security Research:** Nghiên cứu kỹ thuật tấn công, phòng thủ, phương thức khai thác và cơ chế bảo vệ hệ thống.

- Thông tin về lỗ hổng bảo mật, mã định danh CVE, điểm CVSS, IOC, TTP (Tactics, Techniques and Procedures), MITRE ATT&CK, chữ ký mã độc, malware family, chiến dịch tấn công và các chỉ dấu xâm nhập được tổng hợp từ những nguồn có sẵn tại thời điểm nghiên cứu. Các thông tin này có thể chưa được xác minh độc lập, chưa đầy đủ hoặc không còn chính xác tại thời điểm sử dụng. Người dùng cần đối chiếu với các nguồn chính thức và cơ sở dữ liệu chuyên ngành, bao gồm:
  - [NIST National Vulnerability Database (NVD)](https://nvd.nist.gov/): Cơ sở dữ liệu lỗ hổng bảo mật.
  - [MITRE CVE](https://www.cve.org/): Hệ thống định danh lỗ hổng bảo mật.
  - [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): Danh mục lỗ hổng đã bị khai thác thực tế.
  - [MITRE ATT&CK](https://attack.mitre.org/): Cơ sở tri thức về chiến thuật và kỹ thuật của đối tượng đe dọa.
  - [MITRE ATLAS](https://atlas.mitre.org/): Cơ sở tri thức về các mối đe dọa đối với hệ thống AI.
  - [VirusTotal](https://www.virustotal.com/): Nền tảng phân tích và chia sẻ thông tin về tệp tin, URL độc hại.
  - [MalwareBazaar](https://bazaar.abuse.ch/): Cơ sở dữ liệu chia sẻ mẫu mã độc.
  - [URLhaus](https://urlhaus.abuse.ch/): Cơ sở dữ liệu về URL phát tán mã độc.
  - [AbuseIPDB](https://www.abuseipdb.com/): Cơ sở dữ liệu báo cáo địa chỉ IP có dấu hiệu lạm dụng.
  - [YARA](https://virustotal.github.io/yara/): Công cụ nhận diện và phân loại mã độc dựa trên quy tắc.
  - [Sigma](https://sigmahq.io/): Định dạng quy tắc phát hiện mối đe dọa dựa trên log.
  - [OWASP](https://owasp.org/): Tài liệu và hướng dẫn bảo mật ứng dụng.
  - [FIRST CVSS](https://www.first.org/cvss/): Tiêu chuẩn đánh giá mức độ nghiêm trọng của lỗ hổng bảo mật.

- **Đối với mã độc và các thành phần có khả năng gây hại:** Repository có thể chứa hoặc tham chiếu đến malware samples, malicious scripts, exploit code, payload, shellcode, ransomware samples, trojan, spyware, rootkit, botnet components và các thành phần có hành vi nguy hiểm khác nhằm phục vụ nghiên cứu, phân tích, phân loại, phát hiện và xây dựng biện pháp phòng thủ. Những thành phần này có thể gây mất dữ liệu, rò rỉ thông tin, phá hoại hệ thống hoặc ảnh hưởng đến tính toàn vẹn và tính sẵn sàng của môi trường thực thi. Người sử dụng tuyệt đối không thực thi các thành phần chưa được xác minh trên hệ thống thật hoặc môi trường có chứa dữ liệu quan trọng. Việc nghiên cứu và phân tích cần được thực hiện trong môi trường cách ly, có kiểm soát và áp dụng các biện pháp an toàn phù hợp.

- **Đối với công cụ khai thác và kỹ thuật tấn công:** Các scripts, exploits, PoC, payload, mã nguồn thử nghiệm và tài liệu kỹ thuật có thể mô tả hoặc triển khai những kỹ thuật thường được sử dụng trong các hoạt động tấn công mạng. Những nội dung này chỉ được sử dụng cho mục đích nghiên cứu bảo mật, kiểm thử có ủy quyền, đánh giá khả năng phòng thủ và xác minh lỗ hổng trong phạm vi được phép. Nghiêm cấm sử dụng repository để truy cập trái phép, chiếm quyền điều khiển, đánh cắp dữ liệu, phát tán mã độc, phá hoại hệ thống, duy trì truy cập trái phép hoặc thực hiện bất kỳ hành vi vi phạm pháp luật nào.

- **Đối với IOC và Threat Intelligence:** Các chỉ dấu như IP address, domain, URL, file hash, email address, certificate fingerprint, mutex, registry key và các dữ liệu nhận diện mối đe dọa khác chỉ phản ánh thông tin quan sát được tại một thời điểm hoặc trong một bối cảnh nhất định. Một IOC không mặc nhiên chứng minh một hệ thống, địa chỉ IP, tên miền hoặc tệp tin là độc hại trong mọi trường hợp. IOC có thể hết hiệu lực, bị tái sử dụng, bị giả mạo hoặc dẫn đến false positive. Không nên sử dụng IOC làm căn cứ duy nhất để chặn, cách ly hoặc đưa ra kết luận về một đối tượng khi chưa có quá trình xác minh bổ sung.

- **Đối với YARA, Sigma và các quy tắc phát hiện:** Các rules, signatures, detection logic và hunting queries được cung cấp chỉ nhằm hỗ trợ quá trình phát hiện và điều tra. Chúng có thể tạo ra false positive (phát hiện nhầm), false negative (bỏ sót mối đe dọa), không tương thích với một số phiên bản phần mềm hoặc không phát hiện được các biến thể mới. Người sử dụng cần kiểm thử, xác minh, đánh giá tác động và điều chỉnh các quy tắc trước khi triển khai trên môi trường production.

- **Đối với kết quả phân tích tự động và AI:** Mọi kết quả phát hiện lỗ hổng, phân tích mã độc, phân loại malware, trích xuất IOC, nhận diện TTP, đánh giá mức độ nguy hiểm hoặc cảnh báo bảo mật được tạo ra bởi scripts, công cụ tự động, hệ thống AI và các mô hình máy học chỉ mang tính chất **tham khảo và hỗ trợ phân tích ban đầu**. Kết quả có thể thiếu chính xác, không đầy đủ hoặc bị ảnh hưởng bởi dữ liệu đầu vào. Không được xem kết quả tự động là kết luận pháp chứng số, xác nhận mã độc, chứng nhận hệ thống an toàn hoặc bằng chứng duy nhất để đưa ra quyết định ứng cứu sự cố. Những phát hiện quan trọng cần được chuyên gia có chuyên môn xác minh độc lập.

- **Đối với dữ liệu nhạy cảm và mẫu nghiên cứu:** Repository có thể chứa các dữ liệu kỹ thuật, mẫu mã độc, thông tin cấu hình, log, memory dump, packet capture hoặc dữ liệu phục vụ phân tích bảo mật. Người đóng góp phải bảo đảm không đưa vào repository thông tin cá nhân, thông tin xác thực, mật khẩu, API keys, private keys, access tokens, dữ liệu khách hàng hoặc thông tin nội bộ chưa được phép công bố. Không tải lên các mẫu mã độc, dữ liệu điều tra hoặc tài liệu mật nếu không có quyền hợp pháp và sự cho phép cần thiết.

- **Đối với lỗ hổng chưa được công bố và nghiên cứu bảo mật:** Các phát hiện liên quan đến zero-day, lỗ hổng chưa được vá, exploit chưa công bố hoặc kỹ thuật tấn công có khả năng ảnh hưởng đến hệ thống đang hoạt động cần được xử lý theo nguyên tắc Responsible Disclosure. Không tự ý công khai thông tin nhạy cảm, dữ liệu khai thác hoặc chi tiết kỹ thuật có thể tạo điều kiện cho việc tấn công các hệ thống chưa được bảo vệ. Việc chia sẻ và công bố cần cân nhắc mức độ ảnh hưởng, quyền lợi của bên bị ảnh hưởng và quy trình phối hợp xử lý phù hợp.

- **Về trách nhiệm sử dụng:** Người sử dụng và người đóng góp cho repository tự chịu trách nhiệm về việc truy cập, tải xuống, lưu trữ, phân tích, thực thi, triển khai và sử dụng các tài nguyên được cung cấp. Nhóm phát triển và duy trì repository không chịu trách nhiệm đối với bất kỳ thiệt hại trực tiếp hoặc gián tiếp nào phát sinh từ việc sử dụng sai mục đích, thực thi mã độc ngoài môi trường an toàn, triển khai quy tắc phát hiện không phù hợp, đánh giá sai kết quả phân tích hoặc sử dụng thông tin lỗi thời.

- **Về tính cập nhật:** An ninh mạng là lĩnh vực thay đổi liên tục. Các lỗ hổng mới, biến thể malware, kỹ thuật tấn công, chiến dịch APT, IOC và phương thức né tránh phát hiện có thể xuất hiện bất cứ lúc nào. Nhóm duy trì repository không cam kết mọi tài liệu, quy tắc, chữ ký, IOC, mã nguồn hoặc mẫu phân tích luôn được cập nhật, đầy đủ và tương thích với mọi môi trường. Người sử dụng cần chủ động xác minh phiên bản, nguồn gốc và thời điểm cập nhật trước khi áp dụng.

- Nếu bạn là chuyên gia an toàn thông tin, nhà nghiên cứu bảo mật, chuyên gia phân tích mã độc, chuyên gia Threat Intelligence, chuyên gia DFIR hoặc người phát hiện sai sót trong tài liệu, mã nguồn, rules file, signatures, IOC hay phương pháp phân tích được cung cấp, rất mong nhận được phản hồi, báo cáo lỗi hoặc Pull Request (PR) để cộng đồng cùng xác minh, cải thiện và cập nhật repository.

**Việc truy cập, tải xuống hoặc sử dụng bất kỳ thành phần nào trong repository đồng nghĩa với việc người sử dụng đã đọc, hiểu và tự chịu trách nhiệm đối với các điều kiện miễn trừ trách nhiệm nêu trên.**
