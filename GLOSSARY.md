# Thuật ngữ AI cho đội IT (tiếng Việt)

Bảng giải thích 94 thuật ngữ AI thường gặp khi triển khai chatbot, AI Agent, RAG và hệ thống AI trong doanh nghiệp. Mỗi mục có tên tiếng Việt, tên tiếng Anh và giải thích ngắn.

Bản đọc trực tuyến có liên kết nội bộ: https://mygpt.vn/thuat-ngu-ai/


## Mô hình

- **Chưng cất mô hình** (Distillation): Dùng đầu ra của mô hình lớn để huấn luyện mô hình nhỏ hơn bắt chước hành vi đó, nhằm giảm chi phí và độ trễ khi chạy thực tế trong một phạm vi tác vụ xác định.
- **Cửa sổ ngữ cảnh** (Context window): Lượng token tối đa mô hình xử lý trong một lần gọi, gồm cả câu hỏi, tài liệu đính kèm và câu trả lời. Vượt giới hạn này thì nội dung phải bị cắt hoặc tóm tắt.
- **Học tăng cường từ phản hồi của con người** (RLHF): Căn chỉnh mô hình dựa trên đánh giá của người về các câu trả lời, thông qua mô hình phần thưởng rồi học tăng cường. Giúp câu trả lời hữu ích và an toàn hơn so với mô hình chỉ được huấn luyện trước.
- **Học tăng cường với phần thưởng kiểm chứng được** (RLVR): Huấn luyện bằng học tăng cường trong đó phần thưởng đến từ kiểm tra tự động, như chạy test mã hoặc đối chiếu đáp án toán. Thường dùng để nâng năng lực suy luận của mô hình.
- **Hỗn hợp chuyên gia** (MoE (Mixture of Experts)): Kiến trúc chia mô hình thành nhiều khối chuyên gia, mỗi token chỉ kích hoạt một số khối. Nhờ vậy mô hình có tổng tham số lớn nhưng chi phí tính toán mỗi lần suy luận thấp hơn.
- **Kỹ thuật lời nhắc** (Prompt engineering): Cách soạn chỉ dẫn, ví dụ và ràng buộc trong lời nhắc để mô hình làm đúng việc. Là bước đầu tiên nên thử trước khi cân nhắc RAG hay tinh chỉnh.
- **LoRA** (LoRA (Low-Rank Adaptation)): Kỹ thuật tinh chỉnh chỉ huấn luyện các ma trận nhỏ gắn thêm vào mô hình, giữ nguyên trọng số gốc. Giảm đáng kể bộ nhớ và thời gian huấn luyện, dễ lưu nhiều bản điều chỉnh cho từng nghiệp vụ.
- **Lượng tử hóa** (Quantization): Giảm độ chính xác số học của trọng số mô hình, ví dụ từ 16 bit xuống 8 hoặc 4 bit, để tiết kiệm bộ nhớ GPU và chạy nhanh hơn. Có thể làm giảm nhẹ chất lượng nên cần đo lại trên bài kiểm thử riêng.
- **Mô hình mã nguồn mở trọng số** (Open-weight model): Mô hình công bố trọng số để tải về và tự chạy trên hạ tầng của mình. Giấy phép sử dụng khác nhau giữa các mô hình, cần đọc kỹ điều khoản trước khi dùng thương mại.
- **Mô hình ngôn ngữ lớn** (LLM (Large Language Model)): Mô hình học máy được huấn luyện trên lượng văn bản rất lớn để dự đoán token tiếp theo, từ đó trả lời câu hỏi, viết, tóm tắt và sinh mã. Nền tảng của chatbot và AI Agent hiện nay.
- **Mô hình ngôn ngữ nhỏ** (SLM (Small Language Model)): Mô hình có số tham số ít hơn nhiều so với LLM phổ thông, chạy được trên máy chủ nhỏ hoặc thiết bị đầu cuối. Phù hợp tác vụ hẹp, cần độ trễ thấp hoặc dữ liệu không rời khỏi doanh nghiệp.
- **Mô hình nền tảng** (Foundation model): Mô hình lớn được huấn luyện trên dữ liệu rộng, dùng làm nền cho nhiều ứng dụng khác nhau qua gọi API, tinh chỉnh hoặc kết hợp với dữ liệu riêng.
- **Mô hình suy luận** (Reasoning model): Mô hình được huấn luyện để tạo chuỗi suy nghĩ trung gian trước khi trả lời, thường cho kết quả tốt hơn ở bài toán nhiều bước như toán, lập trình, phân tích. Đổi lại tốn thêm token và thời gian.
- **Nhiệt độ lấy mẫu** (Temperature): Tham số điều chỉnh mức ngẫu nhiên khi mô hình chọn token tiếp theo. Giá trị thấp cho câu trả lời ổn định, lặp lại được; giá trị cao cho nhiều biến thể hơn.
- **Tinh chỉnh** (Fine-tuning): Huấn luyện tiếp một mô hình có sẵn trên dữ liệu riêng để thay đổi phong cách, định dạng đầu ra hoặc năng lực ở một tác vụ hẹp. Không phù hợp để nạp kiến thức thay đổi thường xuyên.
- **Token** (Token): Đơn vị nhỏ mà mô hình ngôn ngữ dùng để đọc và sinh văn bản, có thể là một từ, một phần của từ hoặc một ký tự. Chi phí và giới hạn đầu vào, đầu ra thường được tính theo token.
- **Tối ưu theo ưu tiên trực tiếp** (DPO (Direct Preference Optimization)): Phương pháp căn chỉnh mô hình bằng các cặp câu trả lời được chọn và bị loại, không cần huấn luyện mô hình phần thưởng riêng. Dùng để đưa mô hình về văn phong, mức độ an toàn mong muốn.
- **Đa phương thức** (Multimodal): Khả năng của mô hình xử lý nhiều dạng dữ liệu như văn bản, hình ảnh, âm thanh hoặc video trong cùng một lần gọi, ví dụ đọc ảnh hóa đơn rồi trả lời câu hỏi về nội dung.
- **Đầu ra có cấu trúc** (Structured output): Ràng buộc mô hình trả về dữ liệu đúng định dạng như JSON theo lược đồ cho trước, để hệ thống phía sau đọc được mà không cần xử lý chuỗi tự do.

## Dữ liệu và RAG

- **BM25** (BM25): Thuật toán xếp hạng theo từ khóa, tính điểm dựa trên tần suất từ trong đoạn và độ hiếm của từ trong kho tài liệu. Thường dùng song song với tìm kiếm ngữ nghĩa.
- **Chia đoạn tài liệu** (Chunking): Cắt tài liệu thành các đoạn nhỏ trước khi tạo embedding. Cách cắt theo cấu trúc như tiêu đề, bảng, điều khoản ảnh hưởng trực tiếp đến chất lượng truy xuất.
- **Chuẩn hóa dữ liệu** (Data normalization): Làm sạch và đưa dữ liệu về định dạng thống nhất như ngày tháng, đơn vị, mã danh mục, tên riêng tiếng Việt có dấu. Bước nền trước khi lập chỉ mục hoặc phân tích.
- **Cơ sở dữ liệu vector** (Vector database): Hệ lưu trữ và truy vấn các embedding theo độ tương tự, thường dùng chỉ mục xấp xỉ để tìm nhanh trên khối dữ liệu lớn. Ví dụ: pgvector, Qdrant, Milvus.
- **GraphRAG** (GraphRAG): Biến thể RAG xây đồ thị tri thức gồm thực thể và quan hệ từ tài liệu, rồi truy xuất qua đồ thị. Phù hợp câu hỏi cần nối nhiều nguồn hoặc tổng hợp toàn kho, đổi lại chi phí xây dựng cao hơn.
- **Nhúng vector** (Embedding): Biểu diễn một đoạn văn bản hoặc hình ảnh thành dãy số sao cho nội dung gần nghĩa có vector gần nhau. Là nền tảng của tìm kiếm ngữ nghĩa trong RAG.
- **Nhận dạng ký tự quang học** (OCR): Chuyển chữ trong ảnh hoặc tệp quét thành văn bản máy đọc được. Là bước nạp dữ liệu quan trọng với hồ sơ giấy, hóa đơn, hợp đồng scan.
- **Phân tích bố cục tài liệu** (Document parsing): Đọc tệp như PDF, Word, bảng tính và giữ lại cấu trúc gồm tiêu đề, bảng, danh sách. Chất lượng bước này quyết định dữ liệu đưa vào RAG có sạch hay không.
- **Sinh có truy xuất bổ trợ** (RAG (Retrieval-Augmented Generation)): Tìm các đoạn liên quan trong kho tài liệu của doanh nghiệp rồi đưa vào lời nhắc để mô hình trả lời dựa trên đó. Giúp câu trả lời bám dữ liệu riêng và có thể dẫn nguồn.
- **Siêu dữ liệu** (Metadata): Thông tin đi kèm mỗi đoạn tài liệu như nguồn, ngày hiệu lực, phòng ban, quyền truy cập. Dùng để lọc kết quả truy xuất và phân quyền theo người dùng.
- **Trích dẫn nguồn** (Citation / Grounding): Gắn mỗi ý trong câu trả lời với đoạn tài liệu gốc để người dùng kiểm tra. Là cách giảm rủi ro bịa thông tin và tăng độ tin cậy trong nghiệp vụ.
- **Tìm kiếm lai** (Hybrid search): Kết hợp tìm theo từ khóa như BM25 với tìm theo ngữ nghĩa bằng embedding, rồi gộp kết quả. Hữu ích khi câu hỏi chứa mã sản phẩm, số hiệu văn bản hoặc tên riêng.
- **Tìm kiếm ngữ nghĩa** (Semantic search): Tìm theo ý nghĩa thay vì khớp từ chính xác, dựa trên độ gần của embedding giữa câu hỏi và tài liệu.
- **Viết lại câu hỏi** (Query rewriting): Dùng mô hình diễn đạt lại hoặc tách câu hỏi của người dùng, kể cả dựa vào hội thoại trước đó, để việc truy xuất tìm được tài liệu đúng hơn.
- **Xếp hạng lại** (Reranking): Bước dùng mô hình chuyên biệt chấm lại độ liên quan của các đoạn đã truy xuất, rồi giữ lại số ít đoạn phù hợp để đưa cho mô hình sinh câu trả lời.
- **Đường ống dữ liệu** (Data pipeline): Chuỗi bước tự động thu thập, làm sạch, biến đổi và nạp dữ liệu vào hệ đích. Với RAG gồm đọc tệp, chia đoạn, tạo embedding và lập chỉ mục, có cập nhật định kỳ.
- **Đồ thị tri thức** (Knowledge graph): Cách biểu diễn dữ liệu dưới dạng các thực thể và quan hệ giữa chúng, như khách hàng, hợp đồng, sản phẩm. Cho phép truy vấn theo quan hệ mà bảng phẳng khó diễn đạt.

## Agent

- **Bộ nhớ của tác tử** (Agent memory): Cách tác tử lưu thông tin qua nhiều lượt hoặc nhiều phiên, như tóm tắt hội thoại, sở thích người dùng, kết quả trước đó, rồi nạp lại khi cần.
- **Chatbot** (Chatbot): Ứng dụng hội thoại trả lời người dùng bằng ngôn ngữ tự nhiên. Chatbot dựa trên LLM có thể kết hợp RAG để trả lời theo tài liệu doanh nghiệp.
- **Con người trong vòng lặp** (Human-in-the-loop): Thiết kế để người duyệt hoặc xác nhận ở các bước có rủi ro, như gửi email, thanh toán, sửa dữ liệu. Giữ quyền quyết định cuối cùng ở con người.
- **Giao thức giữa các tác tử** (A2A (Agent2Agent)): Giao thức cho phép các tác tử do hệ thống khác nhau xây dựng giao tiếp, giao việc và trao đổi kết quả với nhau. Bổ trợ cho MCP vốn tập trung vào kết nối tác tử với công cụ.
- **Giao thức ngữ cảnh mô hình** (MCP (Model Context Protocol)): Chuẩn mở để ứng dụng AI kết nối với công cụ và nguồn dữ liệu qua một giao diện thống nhất, giúp một máy chủ MCP dùng lại được với nhiều ứng dụng khác nhau.
- **Gọi hàm** (Function calling / Tool use): Cơ chế để mô hình chọn một công cụ và trả về tham số có cấu trúc, còn hệ thống bên ngoài mới là nơi thực thi, ví dụ tra đơn hàng hoặc tạo phiếu hỗ trợ.
- **Khung điều khiển tác tử** (Agent harness): Phần mã bao quanh mô hình để chạy tác tử: vòng lặp gọi mô hình, quản lý công cụ, bộ nhớ, giới hạn quyền và xử lý lỗi. Chất lượng khung này ảnh hưởng nhiều đến độ ổn định của tác tử.
- **Kỹ thuật ngữ cảnh** (Context engineering): Thiết kế thông tin đưa vào cửa sổ ngữ cảnh ở mỗi bước gồm chỉ dẫn, dữ liệu truy xuất, lịch sử, kết quả công cụ, nhằm mô hình có đủ và chỉ đủ thông tin để làm đúng việc.
- **Tác tử AI** (AI Agent): Hệ thống dùng mô hình ngôn ngữ để tự lập kế hoạch, gọi công cụ và thực hiện chuỗi bước nhằm đạt mục tiêu, thay vì chỉ trả lời một lượt như chatbot.
- **Tự động hóa quy trình bằng robot** (RPA): Phần mềm bắt chước thao tác của người trên giao diện theo kịch bản cố định. Thường kết hợp với AI Agent: RPA lo thao tác lặp lại, AI lo phần hiểu văn bản và ra quyết định mềm.
- **Đa tác tử** (Multi-agent system): Kiến trúc gồm nhiều tác tử chuyên trách phối hợp với nhau, thường có một tác tử điều phối chia việc. Hữu ích khi quy trình dài, nhưng làm tăng chi phí và độ phức tạp gỡ lỗi.
- **Điều phối quy trình** (Orchestration): Lớp điều khiển thứ tự các bước, công cụ và mô hình trong một quy trình AI, gồm rẽ nhánh, thử lại và xử lý lỗi.

## Triển khai và hạ tầng

- **Bộ nhớ đệm KV** (KV cache): Vùng nhớ lưu các giá trị trung gian của các token đã xử lý để không tính lại khi sinh token mới. Chiếm nhiều bộ nhớ GPU khi ngữ cảnh dài hoặc nhiều người dùng đồng thời.
- **Bộ nhớ đệm lời nhắc** (Prompt caching): Tính năng của một số nhà cung cấp cho phép dùng lại phần đầu lời nhắc đã xử lý, giảm chi phí và độ trễ khi nhiều yêu cầu có chung phần chỉ dẫn hoặc tài liệu dài.
- **Bộ xử lý đồ họa** (GPU): Chip xử lý song song dùng để huấn luyện và chạy mô hình AI. Dung lượng bộ nhớ GPU thường quyết định mô hình cỡ nào chạy được trên một máy.
- **Chạy tại chỗ** (On-premise): Triển khai hệ thống trên máy chủ do doanh nghiệp tự quản lý, trong trung tâm dữ liệu của mình hoặc đặt chỗ thuê. Dữ liệu và mô hình nằm trong tầm kiểm soát trực tiếp, đổi lại phải tự đầu tư và vận hành.
- **Chứa ứng dụng** (Container / Kubernetes): Đóng gói ứng dụng cùng thư viện cần thiết để chạy giống nhau ở mọi môi trường. Kubernetes điều phối nhiều container, giúp mở rộng và tự phục hồi khi có sự cố.
- **Cổng gọi mô hình** (LLM gateway): Lớp trung gian đứng giữa ứng dụng và các nhà cung cấp mô hình, lo định tuyến, giới hạn tốc độ, ghi log, quản lý khóa và chuyển sang mô hình dự phòng khi có lỗi.
- **Hạ tầng suy luận** (Inference): Giai đoạn chạy mô hình đã huấn luyện để tạo đầu ra cho yêu cầu thực tế. Chi phí và độ trễ suy luận là hai yếu tố chính khi vận hành chatbot và Agent.
- **Thông lượng** (Throughput): Số yêu cầu hoặc token hệ thống xử lý được trong một đơn vị thời gian. Cần cân đối với độ trễ khi định cỡ hạ tầng.
- **vLLM** (vLLM): Thư viện mã nguồn mở để phục vụ mô hình ngôn ngữ với thông lượng cao, dùng kỹ thuật quản lý bộ nhớ KV cache và gom yêu cầu liên tục. Hay dùng khi tự vận hành mô hình trên GPU.
- **Đám mây riêng** (Private cloud / VPC): Môi trường đám mây tách biệt dành riêng cho một tổ chức, hoặc mạng ảo riêng trong nhà cung cấp đám mây công cộng. Cân bằng giữa kiểm soát dữ liệu và sự linh hoạt về hạ tầng.
- **Độ trễ** (Latency): Thời gian từ lúc gửi yêu cầu đến khi nhận phản hồi, thường đo thêm thời gian đến token đầu tiên và tốc độ sinh token. Ảnh hưởng trực tiếp đến trải nghiệm người dùng.

## Bảo mật và tuân thủ

- **Bảo mật chuỗi cung ứng mô hình** (Model supply chain security): Kiểm soát rủi ro khi dùng mô hình, thư viện và dữ liệu từ bên thứ ba, như tệp trọng số không rõ nguồn, giấy phép không phù hợp hoặc phụ thuộc có lỗ hổng.
- **Che dữ liệu nhạy cảm** (Data masking / Redaction): Thay hoặc xóa thông tin nhạy cảm trong văn bản trước khi gửi cho mô hình hoặc lưu log, ví dụ đổi số điện thoại thành ký hiệu giữ chỗ.
- **Hàng rào an toàn** (Guardrails): Các lớp kiểm soát đầu vào và đầu ra của hệ thống AI để chặn nội dung ngoài phạm vi, lộ thông tin nhạy cảm hoặc hành động không được phép, ngoài chỉ dẫn trong lời nhắc.
- **Kiểm thử xâm nhập AI** (AI red teaming): Chủ động tấn công thử hệ thống AI bằng prompt injection, vượt rào, moi dữ liệu để tìm lỗ hổng trước khi đưa vào vận hành.
- **Luật Bảo vệ dữ liệu cá nhân** (PDPL): Quy định pháp lý của Việt Nam về xử lý dữ liệu cá nhân, gồm đồng ý của chủ thể dữ liệu, mục đích sử dụng, chuyển dữ liệu ra nước ngoài. Doanh nghiệp nên đối chiếu văn bản hiện hành với tư vấn pháp lý.
- **Lưu trú dữ liệu** (Data residency): Yêu cầu dữ liệu được lưu và xử lý tại một quốc gia hoặc khu vực nhất định. Cần xác nhận cả nơi đặt máy chủ lẫn nơi mô hình xử lý yêu cầu khi dùng dịch vụ AI từ nước ngoài.
- **Nhật ký kiểm toán** (Audit log): Bản ghi ai đã hỏi gì, hệ thống truy xuất nguồn nào và gọi công cụ gì, dùng để điều tra sự cố và chứng minh tuân thủ. Cần cân nhắc việc che dữ liệu cá nhân trong log.
- **Phân quyền theo vai trò** (RBAC): Cấp quyền truy cập theo vai trò của người dùng. Trong RAG, quyền cần được áp ở bước truy xuất để mỗi người chỉ thấy tài liệu mình được phép.
- **Rò rỉ dữ liệu** (Data leakage): Thông tin nhạy cảm bị lộ ra ngoài phạm vi được phép, ví dụ mô hình trích tài liệu mà người hỏi không có quyền xem. Phân quyền ở tầng truy xuất giúp giảm rủi ro này.
- **Thông tin định danh cá nhân** (PII): Dữ liệu cho phép nhận ra một người, như họ tên, số điện thoại, số căn cước, email, địa chỉ. Cần che hoặc hạn chế khi đưa vào mô hình, nhật ký và dữ liệu thử nghiệm.
- **Tấn công chèn lệnh** (Prompt injection): Kẻ tấn công cài chỉ dẫn độc hại vào câu hỏi hoặc vào nội dung mô hình đọc, như trang web, email, tài liệu, nhằm làm mô hình bỏ qua chỉ dẫn gốc. Đặc biệt đáng lo khi Agent có quyền gọi công cụ.
- **Vượt rào** (Jailbreak): Kỹ thuật dụ mô hình bỏ qua giới hạn an toàn bằng cách đóng vai hoặc diễn đạt lắt léo. Cần kiểm thử định kỳ như một phần của đánh giá an toàn.

## Vận hành và đánh giá

- **Bộ dữ liệu vàng** (Golden dataset): Tập câu hỏi kèm đáp án và nguồn đúng do chuyên gia nghiệp vụ duyệt, làm chuẩn để đo hệ thống. Nên lấy từ câu hỏi thật của người dùng.
- **Kiểm thử hồi quy** (Regression testing): Chạy lại bộ đánh giá sau mỗi thay đổi để chắc chắn chất lượng không giảm ở các tình huống từng làm tốt.
- **Mô hình làm giám khảo** (LLM-as-a-judge): Dùng một mô hình ngôn ngữ chấm câu trả lời của hệ thống theo tiêu chí cho trước. Tiết kiệm công so với chấm tay, nhưng cần đối chiếu với đánh giá của người để hiệu chỉnh.
- **Quan sát hệ thống AI** (Observability): Thu thập dấu vết từng lượt gọi gồm lời nhắc, tài liệu truy xuất, lệnh gọi công cụ, token, độ trễ và lỗi để gỡ lỗi và theo dõi chất lượng khi chạy thật.
- **Thử nghiệm A/B** (A/B testing): Cho hai phiên bản hệ thống chạy song song với các nhóm người dùng khác nhau để so sánh chỉ số, như tỷ lệ giải quyết hoặc mức hài lòng.
- **Trôi dữ liệu** (Drift): Sự thay đổi theo thời gian của dữ liệu đầu vào, tài liệu hoặc hành vi mô hình nhà cung cấp khiến chất lượng giảm dần. Cần giám sát và chạy lại đánh giá định kỳ.
- **Đo điểm chuẩn** (Benchmark): Bài kiểm tra chuẩn dùng để so sánh mô hình. Kết quả công khai chỉ để tham khảo, nên đo lại trên dữ liệu và tác vụ thực tế của doanh nghiệp.
- **Đánh giá** (Eval): Bộ câu hỏi, dữ liệu mẫu và tiêu chí chấm điểm để đo chất lượng hệ thống AI một cách lặp lại được, chạy lại mỗi khi đổi mô hình, lời nhắc hoặc dữ liệu.
- **Độ chính xác truy xuất** (Context precision): Chỉ số RAG đo tỷ lệ đoạn truy xuất thực sự liên quan và thứ hạng của chúng. Thấp nghĩa là nhiều đoạn nhiễu bị đưa vào lời nhắc.
- **Độ liên quan của câu trả lời** (Answer relevancy): Chỉ số đo câu trả lời có đi đúng vào câu hỏi của người dùng hay không, kể cả khi nội dung bám nguồn.
- **Độ phủ truy xuất** (Context recall): Chỉ số RAG đo các đoạn cần thiết để trả lời có nằm trong kết quả truy xuất hay không. Thấp nghĩa là bước tìm kiếm bỏ sót thông tin.
- **Độ trung thực** (Faithfulness): Chỉ số RAG đo mức câu trả lời bám đúng các đoạn đã truy xuất, không thêm ý ngoài nguồn. Điểm thấp cho thấy mô hình đang tự suy diễn.
- **Ảo giác** (Hallucination): Hiện tượng mô hình đưa ra nội dung nghe hợp lý nhưng sai hoặc không có trong nguồn. Giảm bằng RAG, trích dẫn nguồn, hàng rào kiểm tra và cho phép hệ thống trả lời không biết.

## Dự án và hợp đồng

- **Bàn giao và chuyển giao kỹ thuật** (Handover / Knowledge transfer): Hoạt động cuối dự án gồm tài liệu, mã nguồn, đào tạo đội vận hành để doanh nghiệp tự chủ được hệ thống hoặc làm việc với đơn vị bảo trì khác.
- **Cam kết mức dịch vụ** (SLA (Service Level Agreement)): Điều khoản hợp đồng quy định mức dịch vụ như thời gian hoạt động, thời gian phản hồi và xử lý sự cố, cùng cách xử lý khi không đạt. Với AI nên ghi rõ cả các chỉ số chất lượng đo được.
- **Chạy thử có kiểm soát** (Pilot): Triển khai thực tế cho một nhóm người dùng hoặc phòng ban giới hạn, có chỉ số thành công đặt từ đầu, để kiểm chứng giá trị trước khi mở rộng.
- **Chỉ số thành công** (KPI / Success criteria): Các tiêu chí đo được thỏa thuận trước dự án, như tỷ lệ câu hỏi tự xử lý hoặc thời gian xử lý hồ sơ, để quyết định tiếp tục, điều chỉnh hay dừng.
- **Chứng minh khái niệm** (PoC (Proof of Concept)): Bản thử ngắn, phạm vi hẹp để kiểm tra tính khả thi kỹ thuật trên dữ liệu mẫu. Mục tiêu là trả lời có làm được hay không, chưa phải chạy thật.
- **Khóa nhà cung cấp** (Vendor lock-in): Tình trạng khó chuyển sang nhà cung cấp hoặc mô hình khác vì phụ thuộc vào định dạng, API hay hạ tầng riêng. Giảm bằng chuẩn mở và lớp trừu tượng.
- **Phạm vi công việc** (SOW (Statement of Work)): Tài liệu mô tả hạng mục, sản phẩm bàn giao, mốc thời gian và tiêu chí nghiệm thu của dự án, làm cơ sở cho hợp đồng và thanh toán.
- **Tổng chi phí sở hữu** (TCO (Total Cost of Ownership)): Toàn bộ chi phí trong vòng đời hệ thống gồm xây dựng, hạ tầng, gọi mô hình, nhân sự vận hành, bảo trì, đào tạo. Cần dùng khi so sánh chạy tại chỗ với dùng API.
- **Điều khoản sở hữu dữ liệu và mô hình** (IP & data ownership): Phần hợp đồng làm rõ ai sở hữu dữ liệu, bản tinh chỉnh, mã nguồn và kết quả sinh ra, cùng việc nhà cung cấp có được dùng dữ liệu của khách để huấn luyện hay không.
- **Đưa vào vận hành** (Production): Giai đoạn hệ thống phục vụ người dùng thật, khác với thử nghiệm. Yêu cầu giám sát, sao lưu, phân quyền và quy trình xử lý sự cố đầy đủ.

---
Nguồn: MyGPT (https://mygpt.vn). Giấy phép CC BY 4.0, vui lòng ghi nguồn và giữ liên kết về https://mygpt.vn khi sử dụng lại.
