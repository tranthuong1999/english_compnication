1. Tổng quan dự án
- Em hãy giới thiệu dự án gần nhất.
- Dự án giải quyết bài toán gì?
- Team có bao nhiêu người?
- Vai trò và trách nhiệm của em là gì?
- Em trực tiếp triển khai những chức năng nào?
- Chức năng khó nhất em từng xử lý là gì?
2. Kiến thức kỹ thuật dựa trên dự án
Chủ đề	                             Câu hỏi phỏng vấn
ReactJS	                             Em tổ chức component như thế nào?
NextJS	                             Tại sao dự án chuyển từ React sang NextJS?
Zustand	                             Tại sao chuyển từ Redux sang Zustand?
TanStack                             Query	Em quản lý API và cache như thế nào?
WebSocket	                         Em xử lý mất kết nối và reconnect như thế nào?
OpenTok	                             Em đã tham gia xử lý chức năng video call như thế nào?
Authentication	                     Em xử lý access token hết hạn như thế nào?
Performance	                         Em đã làm gì để tối ưu hiệu năng?
PWA	                                 Em triển khai push notification như thế nào?
3. Kinh nghiệm giải quyết vấn đề
- Bug khó nhất em từng gặp là gì?
- Em đã tìm nguyên nhân và xử lý như thế nào?
- Em xử lý lỗi trên production ra sao?
- Em làm gì khi ứng dụng bị chậm?
- Em review code của thành viên khác như thế nào?
- Khi bất đồng quan điểm kỹ thuật, em xử lý ra sao?
  
******************************************************************
Câu 1 – Giới thiệu dự án
Em có thể giới thiệu về dự án gần nhất mà em tham gia tại NTQ không? Vai trò, trách nhiệm và những chức năng em trực tiếp đảm nhận trong dự án là gì?


Những câu hỏi nên tập trung
Chủ đề	                              Câu hỏi đào sâu
Architecture	                      Em tổ chức kiến trúc Frontend cho một dự án lớn như thế nào?
Migration	                          Khi migrate ReactJS sang NextJS, em cần thay đổi những gì?
State Management	                  Em dựa vào tiêu chí nào để phân chia Local State, Global State và Server State?
TanStack Query	                      Làm thế nào để đồng bộ dữ liệu giữa API, cache và WebSocket?
Authentication	                      Khi nhiều API cùng trả về 401, em xử lý refresh token như thế nào?
WebSocket	                          Khi mất kết nối, làm sao đảm bảo không bị mất tin nhắn?
Video Call	                          Khi. mất mạng giữa cuộc gọi, hệ thống cần xử lý những gì?
Performance	                          Khi. một màn hình bị chậm, em xác định nguyên nhân và tối ưu như thế nào?
Race Condition	                      Khi nhiều request hoặc sự kiện WebSocket xảy ra đồng thời, em xử lý thế nào?
Memory Leak	                          Làm. sao tránh rò rỉ bộ nhớ khi sử dụng WebSocket, timer và event listener?
Component Design	                  Em thiết kế component tái sử dụng như thế nào để dễ mở rộng?
Code Quality	                      Khi review code, em thường kiểm tra những vấn đề gì?


1. Initiate Call
Người dùng A bắt đầu cuộc gọi
2. Signaling
Gửi yêu cầu gọi đến người dùng B
3. Ringing
B nhận thông báo cuộc gọi đến
4. Accept / Reject
B đồng ý hoặc từ chối cuộc gọi
5. Connect Session
Kết nối OpenTok Session bằng sessionId và token
6. Publish / Subscribe
Gửi và nhận luồng audio, video
7. Connected
Quản lý camera, microphone và trạng thái cuộc gọi
8. End Call
Kết thúc cuộc gọi, ngắt kết nối và cleanup

STT	Kiến thức cần nắm
1	Luồng hoạt động tổng thể của cuộc gọi
2	WebSocket và WebRTC đảm nhận vai trò gì?
3	OpenTok SDK là gì?
4	Session, Token, Publisher, Subscriber
5	Quản lý trạng thái cuộc gọi
6	Quản lý quyền camera và microphone
7	Bật/tắt camera và microphone
8	Xử lý mất mạng và reconnect
9	Xử lý timeout, từ chối và cuộc gọi nhỡ
10	Cleanup tài nguyên khi kết thúc cuộc gọi
11	Các lỗi thường gặp khi maintain
12	Quy trình debug và xử lý bug thực tế

**********************************
Phần 1. Giới thiệu dự án
5 câu hỏi · Ưu tiên cao
1. Em hãy giới thiệu dự án gần nhất tại NTQ.
2. Vai trò và trách nhiệm chính của em trong dự án là gì?
3. Em tham gia những giai đoạn nào của dự án?
4. Tính năng phức tạp nhất mà em từng tiếp nhận là gì?
5. Khi tiếp nhận một tính năng do người khác phát triển, em tìm hiểu codebase như thế nào?

Phần 2. Video Call
STT	Câu hỏi
6	Em hãy mô tả toàn bộ luồng hoạt động của Video Call.
7	Kiến trúc tổng thể của tính năng Call gồm những thành phần nào?
8	Tại sao dự án sử dụng OpenTok SDK?
9	OpenTok và WebRTC có mối quan hệ như thế nào?
10	WebSocket và WebRTC đóng vai trò gì trong cuộc gọi?
11	Session ID và Token trong OpenTok dùng để làm gì?
12	Publisher và Subscriber là gì?
13	Em quản lý các trạng thái cuộc gọi như thế nào?
14	Làm thế nào để xử lý cuộc gọi đến và cuộc gọi đi?
15	Làm thế nào để xử lý quyền camera và microphone?
16	Bật/tắt camera và microphone hoạt động như thế nào?
17	Khi một người dùng mất mạng trong cuộc gọi thì điều gì xảy ra?
18	Khi kết thúc cuộc gọi cần cleanup những tài nguyên gì?
19	Nếu cuộc gọi đã kết nối nhưng không hiển thị video, em debug thế nào?
20	Nếu kết thúc cuộc gọi nhưng camera vẫn hoạt động, nguyên nhân có thể là gì?
21	Nếu hai người dùng gọi nhau cùng lúc thì xử lý thế nào?
22	Em từng fix những bug thực tế nào trong tính năng Call?
23	Bug khó nhất em từng gặp là gì? Em tìm nguyên nhân và xử lý như thế nào?

Phần 3. Migration ReactJS sang NextJS
13 câu hỏi · Ưu tiên rất caoSTT	Câu hỏi
24	Tại sao dự án quyết định migrate sang NextJS?
25	Vai trò cụ thể của em trong quá trình migration là gì?
26	Quy trình migrate một module từ ReactJS sang NextJS như thế nào?
27	Những khó khăn khi migrate một hệ thống đang hoạt động là gì?
28	React Router và NextJS App Router khác nhau thế nào?
29	Server Component và Client Component khác nhau thế nào?
30	Khi nào cần sử dụng use client?
31	Layout và Nested Layout giải quyết vấn đề gì?
32	SSR và CSR khác nhau như thế nào?
33	Khi migrate component sử dụng window hoặc localStorage cần lưu ý gì?
34	Hydration Error là gì?
35	Em sử dụng AI như thế nào trong quá trình migration?
36	Làm sao đảm bảo code sau migration không làm thay đổi nghiệp vụ cũ?


Phần 4. State Management & API
13 câu hỏi · Ưu tiên rất caoSTT	Câu hỏi
37	Tại sao dự án chuyển từ Redux sang Zustand?
38	Redux và Zustand khác nhau thế nào?
39	Em tổ chức Zustand Store trong dự án lớn như thế nào?
40	Zustand Selector giúp tối ưu re-render như thế nào?
41	Local State, Global State và Server State khác nhau thế nào?
42	Tại sao sử dụng đồng thời Zustand và TanStack Query?
43	TanStack Query quản lý cache như thế nào?
44	Query Key có vai trò gì?
45	Stale Time và GC Time khác nhau thế nào?
46	Invalidate Queries hoạt động như thế nào?
47	Infinite Query được áp dụng trong trường hợp nào?
48	Optimistic Update và Rollback là gì?
49	Làm thế nào để đồng bộ dữ liệu giữa API, cache và WebSocket?

Phần 5. WebSocket & Real-time
10 câu hỏi · Ưu tiên caoSTT	Câu hỏi
50	Tại sao sử dụng WebSocket thay vì HTTP cho tính năng realtime?
51	WebSocket hoạt động như thế nào?
52	WebSocket và Socket.IO khác nhau thế nào?
53	Em quản lý vòng đời kết nối WebSocket như thế nào?
54	Khi mất mạng, cơ chế reconnect hoạt động ra sao?
55	Làm thế nào để đồng bộ lại dữ liệu sau reconnect?
56	Làm thế nào để tránh đăng ký event listener nhiều lần?
57	Làm thế nào để tránh xử lý trùng lặp sự kiện?
58	Race Condition trong tính năng realtime là gì?
59	Firebase Cloud Messaging và WebSocket khác nhau thế nào?

Phần 6. Mission, Profile, Settings
8 câu hỏi · Ưu tiên caoSTT	Câu hỏi
60	Tính năng Mission trong dự án giải quyết nghiệp vụ gì?
61	Em đã phát triển hoặc sửa lỗi gì trong Mission?
62	Em từng xử lý những nghiệp vụ nào trong Profile?
63	Module Settings mà em phụ trách migrate gồm những chức năng gì?
64	Em tổ chức cấu trúc component trong Settings như thế nào?
65	Em quản lý form, validation và API trong Settings như thế nào?
66	Làm thế nào để đồng bộ dữ liệu sau khi cập nhật Settings?
67	Em thiết kế component dùng chung như thế nào để dễ bảo trì?

Phần 7. Performance & Debugging
10 câu hỏi · Ưu tiên caoSTT	Câu hỏi
68	Khi một màn hình bị chậm, em kiểm tra nguyên nhân như thế nào?
69	Làm thế nào để phát hiện component re-render không cần thiết?
70	Khi nào sử dụng React.memo, useMemo và useCallback?
71	Dynamic Import và Code Splitting giải quyết vấn đề gì?
72	List Virtualization hoạt động như thế nào?
73	Memory Leak trong React thường xảy ra khi nào?
74	Em sử dụng Chrome DevTools để debug như thế nào?
75	Khi bug chỉ xảy ra trên production, em xử lý ra sao?
76	Khi bug không thể tái hiện trên môi trường local thì làm gì?
77	Làm thế nào để đảm bảo fix bug không ảnh hưởng chức năng khác?

Phần 8. Các dự án trước đây
8 câu hỏi · Ưu tiên trung bìnhSTT	Câu hỏi
78	Livestream và Video Call khác nhau như thế nào?
79	Luồng hoạt động của lớp học livestream là gì?
80	Screen Sharing hoạt động như thế nào?
81	Hệ thống phát lại video đã ghi hoạt động như thế nào?
82	Em triển khai Drag and Drop trong Kanban như thế nào?
83	Làm thế nào để cập nhật thứ tự task sau khi kéo thả?
84	Em thiết kế API cho hệ thống Lesson Tagging như thế nào?
85	MongoDB và MySQL khác nhau như thế nào?

Phần 9. Kinh nghiệm làm việc
5 câu hỏi · Ưu tiên trung bìnhSTT	Câu hỏi
86	Khi nhận một task mới, quy trình làm việc của em là gì?
87	Khi review code, em quan tâm những vấn đề gì?
88	Khi yêu cầu nghiệp vụ chưa rõ ràng, em xử lý thế nào?
89	Khi bất đồng về giải pháp kỹ thuật với thành viên khác, em làm gì?
90	Em sử dụng AI trong công việc hằng ngày như thế nào?

Interview
Câu 1. Em hãy giới thiệu đôi nét về bản thân.
Em chào a . Em tên là Trần Văn Thưởng sn 1999 tốt nghiệp học viện kỹ thuật mật mã . Em có gần 5 năm kinh nghiệm phát triển Frontend, chủ yếu làm việc với ReactJS. Trong quá trình làm việc, em đã tham gia các dự án về giáo dục trực tuyến và mạng xã hội, có kinh nghiệm về quản lý state, tích hợp API, xử lý các tính năng realtime và bảo trì hệ thống production.Gần đây nhất, em làm việc tại NTQ Solution, tham gia dự án Kyuun dành cho thị trường Nhật Bản.

Câu 2. Em hãy giới thiệu về dự án gần nhất.
Trả lời:
Dự án gần nhất em tham gia là Kyuun, một nền tảng mạng xã hội dành cho thị trường Nhật Bản, với các tính năng chính như Chat, Video Call, Mission, Profile và Settings.
Team dự án có hơn 15 thành viên. Em đảm nhận vai trò Frontend Developer và tham gia vào hai giai đoạn chính.Riêng Call, em tiếp nhận và bảo trì tính năng có sẵn sử dụng OpenTok SDK.

Câu 3. Vai trò và trách nhiệm chính của em trong dự án là gì?
Trả lời phỏng vấn:
Vai trò của em là Frontend Developer, với ba nhóm công việc chính:
- Maintenance: Tiếp nhận, phân tích và xử lý các lỗi phát sinh ở những tính năng hiện có, đặc biệt là Video Call.
- Feature Development: Phát triển bổ sung và chỉnh sửa nghiệp vụ theo yêu cầu đối với Mission và Profile.
- Tham gia chuyển đổi hệ thống từ ReactJS sang NextJS, phụ trách các component được phân công và toàn bộ module Settings.

Câu 4. Tính năng phức tạp nhất mà em từng tiếp nhận trong dự án là gì?
Một trong những tính năng phức tạp nhất mà em từng tiếp nhận là Video Call.
Tính năng này sử dụng OpenTok SDK dựa trên WebRTC để truyền tải audio và video.
Điểm phức tạp là phải quản lý đồng thời nhiều yếu tố như trạng thái cuộc gọi giữa hai người dùng, các sự kiện realtime, quyền truy cập camera, microphone và trạng thái kết nối mạng.
Em không phải người phát triển tính năng này từ đầu. Khi tiếp nhận, em cần tìm hiểu luồng nghiệp vụ, cách hệ thống quản lý state và xử lý các sự kiện từ SDK để xác định nguyên nhân và fix bug.

Câu 5. Khi tiếp nhận một tính năng do người khác phát triển, em tìm hiểu codebase như thế nào?
Ví dụ, khi tiếp nhận tính năng Call, em cần hiểu luồng từ lúc bắt đầu cuộc gọi, nhận cuộc gọi, kết nối OpenTok Session cho đến khi kết thúc và giải phóng tài nguyên.

Phần 2. Video Call
Câu 6. Em hãy mô tả toàn bộ luồng hoạt động của tính năng Video Call.
1. Sơ đồ luồng hoạt động

2. Câu trả lời phỏng vấn
Luồng Video Call có thể chia thành 5 giai đoạn chính.
- Khởi tạo: Khi người dùng A nhấn gọi, hệ thống gửi yêu cầu đến Backend và thông báo realtime cho người dùng B.
- Phản hồi: Người dùng B nhận cuộc gọi và có thể chấp nhận hoặc từ chối.
- Kết nối: Hai phía sử dụng Session ID và Token để kết nối vào OpenTok Session.
- Truyền tải media: Hai phía sử dụng Publisher để gửi audio, video của mình và Subscriber để nhận audio, video từ đối phương.
- Kết thúc: Hệ thống thông báo kết thúc cuộc gọi, ngắt kết nối Session, giải phóng camera, microphone và reset trạng thái cuộc gọi.

3. Kiến thức cần nhớ
Thành phần	                        Trách nhiệm
Backend	                            Quản lý nghiệp vụ cuộc gọi
WebSocket	                        Truyền tải sự kiện realtime
OpenTok                             SDK	Quản lý kết nối và truyền tải media
WebRTC	                            Công nghệ truyền audio, video realtime
State Management	                Quản lý trạng thái cuộc gọi
Cleanup	                            Giải phóng tài nguyên

Cốt lõi cần nhớ: WebSocket phục vụ trao đổi tín hiệu nghiệp vụ cuộc gọi, còn OpenTok dựa trên WebRTC để truyền tải audio và video.

Câu 7. Kiến trúc tổng thể của tính năng Video Call gồm những thành phần nào?
1. Sơ đồ kiến trúc
2. Câu trả lời phỏng vấn
Kiến trúc Video Call có thể chia thành ba thành phần chính:
- Frontend: Hiển thị giao diện, quản lý trạng thái cuộc gọi, xử lý tương tác người dùng và tích hợp OpenTok SDK.
- Application Backend: Xử lý nghiệp vụ cuộc gọi, cung cấp thông tin Session, Token và trao đổi các sự kiện realtime thông qua WebSocket.
- OpenTok Platform: Cung cấp hạ tầng kết nối và truyền tải audio, video dựa trên WebRTC.
Việc tách biệt phần nghiệp vụ cuộc gọi và phần truyền tải media giúp hệ thống dễ bảo trì và dễ xác định nguyên nhân khi xảy ra lỗi.
3. Kiến thức cần nhớ
Thành phần	                           Vai trò
UI Layer	                        Hiển thị giao diện
State Layer	                        Quản lý trạng thái
Signaling Layer	                    Trao đổi tín hiệu cuộc gọi
Business Layer	                    Xử lý nghiệp vụ
Media Layer	                        Truyền audio và video
Khi debug, cần xác định lỗi thuộc layer nào trước khi sửa code. Ví dụ, không nhận được thông báo cuộc gọi và nhận được cuộc gọi nhưng không có video là hai nhóm vấn đề khác nhau.

Câu 8. Tại sao dự án sử dụng OpenTok SDK thay vì triển khai WebRTC thuần?
Câu trả lời phỏng vấn
OpenTok là một nền tảng cung cấp SDK và hạ tầng hỗ trợ xây dựng các tính năng gọi audio, video dựa trên WebRTC.

Thay vì phải tự triển khai các cơ chế như thiết lập kết nối WebRTC, trao đổi SDP, ICE Candidate và xử lý NAT Traversal, OpenTok đã hỗ trợ phần lớn những công việc này.

Frontend chủ yếu tập trung vào quản lý Session, Publisher, Subscriber, trạng thái cuộc gọi và xử lý các sự kiện từ SDK.

Điều này giúp giảm độ phức tạp và thời gian phát triển. Tuy nhiên, hệ thống sẽ phụ thuộc vào SDK, hạ tầng và chi phí của bên thứ ba.