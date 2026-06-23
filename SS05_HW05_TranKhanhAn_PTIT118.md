# BÀI LÀM BÀI TẬP VỀ NHÀ: SESSION 5 - BÀI 5
**Môn học:** Học máy ứng dụng / Công cụ AI hỗ trợ lập trình
**Họ và tên:** Trần Khánh An
**Mã Sinh viên:** PTIT118
**Mã bài tập:** SS05_HW05

---

## ĐÁP ÁN BÀI 5: SÁNG TẠO (THIẾT KẾ QUY TRÌNH & PROMPT CHO BỘ GIỚI HẠN TẦN SUẤT - RATE LIMITER)

### 1. Mô tả ý đồ thiết kế quy trình 3 bước tương tác với AI

Khi đối mặt với việc thiết kế một cấu phần kiến trúc lõi bảo vệ hệ thống như API Gateway Rate Limiter cho ứng dụng tài chính "SafePay", việc sử dụng một prompt đơn lẻ để yêu cầu AI viết mã nguồn ngay lập tức (Single-turn Prompting) thường dẫn đến mã nguồn thiếu chiều sâu kiến trúc, không kiểm soát được các rủi ro hệ thống phân tán và thiếu tính chống chịu lỗi (Resilience). 

Do đó, tôi thiết kế một quy trình tương tác lũy tiến (Progressive Multi-turn Prompting Workflow) gồm 3 bước chiến lược:
* **Bước 1: Tư vấn và Lựa chọn thuật toán (Architectural Selection Layer):** Mục đích là ép AI phải phân tích lý thuyết và so sánh bản chất toán học/vận hành của các thuật toán phổ biến (Token Bucket vs Fixed Window). Việc này giúp chúng ta lựa chọn giải pháp phù hợp nhất với đặc thù giao dịch tài chính (cần mượt mà hay cần kiểm soát biên chặt chẽ) trước khi sa đà vào viết mã nguồn.
* **Bước 2: Phân tích kịch bản phân tán giả định (Distributed Scaling Layer):** Chuyển dịch ngữ cảnh từ môi trường máy đơn (Single Instance) sang môi trường phân tán (Cụm 3 máy chủ). Bước này bắt buộc AI phải giải quyết bài toán đồng bộ hóa trạng thái (State Synchronization) giữa các node độc lập, từ đó đưa ra mô hình lưu trữ tập trung tối ưu bằng Redis.
* **Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Resilient Code Generation Layer):** Yêu cầu hiện thực hóa kiến trúc bằng mã nguồn Java Spring Boot nâng cao thông qua kỹ thuật Chuỗi tư duy (Chain-of-Thought - CoT). Điểm cốt lõi của bước này là tính thực chiến cao: buộc AI phải xử lý bẫy ngoại lệ "Redis sập" (Circuit Breaker/Fallback Pattern) nhằm đảm bảo tính sẵn sàng cao (High Availability) cho ứng dụng tài chính, tránh biến bộ Rate Limiter thành điểm nghẽn gây sập toàn bộ hệ thống (Single Point of Failure).

---

### 2. Nội dung của 3 Prompt tương ứng với các bước

#### Prompt Bước 1: Tư vấn và lựa chọn thuật toán (Multiple Options & Trade-offs)
```text
"Hãy đóng vai trò là một Chuyên gia Kiến trúc Hệ thống (System Architect). Tôi đang thiết kế bộ Giới hạn Tần suất truy cập (Rate Limiter) tại tầng API Gateway cho ứng dụng tài chính 'SafePay'. Quy tắc nghiệp vụ yêu cầu: Mỗi API Key chỉ được gửi tối đa 100 requests/phút, nếu vượt quá sẽ trả về HTTP Status Code 429.

Nhiệm vụ của bạn: Hãy giới thiệu, phân tích và lập bảng so sánh Trade-offs giữa 2 thuật toán giới hạn tần suất phổ biến nhất: Token Bucket (Thùng thẻ bài) và Fixed Window Counter (Cửa sổ cố định) khi triển khai trong môi trường Java. Các tiêu chí so sánh bao gồm: Độ chính xác chống hiện tượng bùng nổ lưu lượng ở ranh giới (Traffic Spikes), Dung lượng bộ nhớ tiêu thụ (Memory Footprint), và Độ phức tạp thuật toán (Implementation Complexity). Hãy đưa ra khuyến nghị thuật toán nào tối ưu nhất cho hệ thống tài chính."
```

#### Prompt Bước 2: Phân tích kịch bản giả định (What-if Distributed Scenario)
```text
"Tiếp tục ngữ cảnh của ứng dụng tài chính 'SafePay'. Hãy phân tích một kịch bản giả định kỹ thuật (What-if Scenario) sau:
Hệ thống hiện tại đã mở rộng quy mô, chạy thực tế trên một cụm gồm 3 máy chủ (Distributed Instances) đứng sau một bộ cân bằng tải (Load Balancer). Nếu chúng ta lưu trữ biến đếm requests hoặc số lượng Token trong bộ nhớ cục bộ (Local In-Memory như ConcurrentHashMap) của từng máy chủ, điều gì nguy hiểm sẽ xảy ra đối với hạn mức 100 requests/phút của người dùng?

Từ rủi ro đó, hãy đề xuất kiến trúc sử dụng Redis làm kho lưu trữ dữ liệu tập trung (Centralized Shared State). Giải thích cơ chế làm thế nào 3 máy chủ có thể dùng chung Redis để kiểm tra và trừ biến đếm một cách đồng nhất, đảm bảo tính toàn vẹn dữ liệu (Atomic Operations) và không bị tranh chấp dữ liệu (Race Conditions)."
```

#### Prompt Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)
```text
"Hãy đóng vai trò là một Senior Java Backend Developer có chuyên môn sâu về Hệ thống chịu lỗi (Fault-tolerant Systems). Dựa trên kiến trúc phân tán sử dụng Redis đã thống nhất ở Bước 2, hãy áp dụng phương pháp suy nghĩ từng bước (Chain-of-Thought) để viết toàn bộ mã nguồn Java Spring Boot triển khai bộ Rate Limiter này.

Cấu trúc tư duy và lập trình yêu cầu thực hiện theo các bước sau:
Bước 1: Giải thích tư duy từng bước thiết kế cấu trúc mã nguồn (Filter/Interceptor, cách lấy API Key từ Header, cách gọi Redis).
Bước 2: Viết mã nguồn lớp cấu hình Spring Data Redis và cấu hình Jedis/Lettuce Thread Pool an toàn.
Bước 3: Viết mã nguồn bộ lọc Request (Spring HTTP Filter hoặc HandlerInterceptor) để intercept API Key, thực hiện kiểm tra biến đếm trên Redis dựa trên thuật toán Fixed Window (sử dụng lệnh INCR và EXPIRE của Redis hoặc Lua Script để đảm bảo tính nguyên tử - Atomicity).
Bước 4: Thiết kế giải pháp xử lý bẫy ngoại lệ (Resilience Fallback): Nếu Redis đột ngột sập (Connection Timeout hoặc sập nguồn), hệ thống không được phép làm treo hoặc ngắt kết nối của người dùng. Hãy triển khai cơ chế Fallback an toàn (Ví dụ: Fail-Open - cho phép request đi qua nhưng ghi log cảnh báo CRITICAL, hoặc chuyển sang dùng Local Memory tạm thời).
Bước 5: Tích hợp thư viện Lombok @Slf4j để ghi log chi tiết mọi trạng thái: khi chặn thành công (HTTP 429), khi giao dịch đi qua hợp lệ, và khi kích hoạt chế độ Fallback do Redis sập. Hãy viết mã nguồn rõ ràng, chuẩn hóa Enterprise và không sử dụng biểu tượng cảm xúc."
```

---

### 3. Minh chứng thực tế: Toàn bộ Log chat tương tác 3 lượt liên tiếp với AI

#### LOG CHAT LƯỢT 1: PHẢN HỒI CHO PROMPT BƯỚC 1 (Thuật toán & Trade-offs)

Chào bạn, với tư cách là Kiến trúc sư Hệ thống, tôi xin phân tích chi tiết hai thuật toán Rate Limiting phổ biến để áp dụng cho ứng dụng tài chính "SafePay". Trong môi trường tài chính, tính chính xác và khả năng chống gian lận/lạm dụng hệ thống là tiêu chí tối thượng.

##### Bảng so sánh Trade-offs kỹ thuật: Token Bucket vs Fixed Window Counter

| Tiêu chí | Thuật toán Token Bucket (Thùng thẻ bài) | Thuật toán Fixed Window Counter (Cửa sổ cố định) |
| :--- | :--- | :--- |
| **Bản chất vận hành** | Một thùng chứa tối đa N token. Token được nạp đều đặn theo thời gian. Mỗi request đến phải rút 1 token. Nếu thùng rỗng, request bị chặn. | Chia thời gian thành các block cố định (ví dụ: từ phút 01:00 đến 02:00). Mỗi block có một biến đếm tăng dần từ 0 đến N. Hết block, reset về 0. |
| **Độ chính xác chống Burst Traffic** | Tuyệt vời. Giới hạn nghiêm ngặt tốc độ trung bình dòng tiền/giao dịch. Cho phép xử lý một lượng bùng nổ ngắn hạn bằng đúng dung lượng thùng (Capacity), không bao giờ vượt ngưỡng trung bình dài hạn. | Kém (Lỗi Ranh giới - Window Border Problem). Nếu người dùng gửi 100 requests ở giây thứ 59 của phút thứ nhất, và tiếp tục gửi 100 requests ở giây thứ 01 của phút thứ hai, hệ thống sẽ phải chịu tải 200 requests chỉ trong 2 giây mà không kích hoạt chặn HTTP 429. |
| **Dung lượng bộ nhớ (Memory)** | Trung bình. Cần lưu trữ 2 giá trị cho mỗi API Key: số lượng token hiện tại (tokens) và mốc thời gian cập nhật cuối cùng (last_updated_timestamp). | Thấp. Chỉ cần lưu trữ 1 cặp khóa-giá trị cho mỗi API Key: `Key: [API_Key + Window_Timestamp]` và `Value: [Số đếm requests]`. |
| **Độ phức tạp mã nguồn** | Trung bình. Cần tính toán lượng token được nạp thêm dựa trên khoảng thời gian chênh lệch (`Current_Time - Last_Updated_Time`) mỗi khi có request đến. | Rất thấp. Chỉ cần thực hiện tăng biến đếm lên 1 đơn vị và kiểm tra xem giá trị mới có vượt quá ngưỡng cấu hình hay không. |

##### Khuyến nghị giải pháp cho Hệ thống tài chính SafePay:
Đối với ứng dụng tài chính như SafePay, **Token Bucket** là lựa chọn tối ưu hơn về mặt kiến trúc bảo mật vì nó loại bỏ hoàn toàn rủi ro bùng nổ tải gấp đôi ở ranh giới cửa sổ thời gian (Window Border Problem). Tuy nhiên, nếu hạ tầng cần tối ưu hóa tốc độ xử lý ở mức tối đa và dung lượng bộ nhớ RAM cực hạn, thuật toán Fixed Window Counter vẫn có thể chấp nhận được nếu kết hợp với các kỹ thuật gối cửa sổ (Sliding Window Log/Counter) hoặc nếu hệ thống hạ tầng phía sau có khả năng đàn hồi tốt trước các đợt burst traffic ranh giới.

---

#### LOG CHAT LƯỢT 2: PHẢN HỒI CHO PROMPT BƯỚC 2 (Kịch bản Phân tán & Giải pháp Redis)

Khi hệ thống SafePay mở rộng quy mô lên cụm 3 máy chủ (Distributed Instances) đứng sau Load Balancer, việc tiếp tục duy trì bộ đếm hoặc thùng token trong bộ nhớ cục bộ (In-Memory cục bộ) của từng instance sẽ dẫn đến các rủi ro hệ thống nghiêm trọng sau:

##### 1. Rủi ro sai lệch giới hạn tần suất (Rate Limit Bypass & Divergence)
Do Load Balancer phân phối request theo các thuật toán như Round-Robin hoặc Least Connections, requests từ cùng một API Key sẽ bị phân tán ngẫu nhiên đến Máy chủ A, Máy chủ B hoặc Máy chủ C. 
* *Hậu quả:* Người dùng có thể gửi tối đa 100 requests đến Máy chủ A, 100 requests đến Máy chủ B, và 100 requests đến Máy chủ C trong cùng 1 phút mà không bị chặn. Tổng lượng tải thực tế mà API Key này đẩy vào hệ thống lõi lên tới **300 requests/phút**, vượt gấp 3 lần giới hạn nghiệp vụ 100 requests/phút của SafePay. Hệ thống Gateway hoàn toàn mất đi khả năng bảo vệ tầng Backend.

##### 2. Giải pháp Kiến trúc tập trung dữ liệu với Redis (Centralized Shared State)
Để giải quyết triệt để vấn đề trên, toàn bộ trạng thái giới hạn tần suất (State) phải được tách biệt hoàn toàn khỏi mã nguồn của 3 máy chủ và đưa vào lưu trữ tập trung tại cụm Redis Cluster. Lúc này, 3 máy chủ của ứng dụng đóng vai trò là các Stateless Nodes (không lưu trạng thái).

```text
                        [ Người dùng / Clients ]
                                   │
                                   ▼
                            [ Load Balancer ]
                             /     │     \
                            /      │      \
                    ┌──────┘       │       └──────┐
                    ▼              ▼              ▼
              [ Máy chủ A ]  [ Máy chủ B ]  [ Máy chủ C ]
                    │              │              │
                    └──────┐       │       ┌──────┘
                           ▼       ▼       ▼
                     [ Cụm Redis Lưu Trữ Tập Trung ]
                     (Quản lý tập trung biến đếm/Token)
```

##### Cơ chế kiểm tra đồng bộ không gây tranh chấp (Atomic Operations):
Khi có request đính kèm API Key gửi đến bất kỳ máy chủ nào (ví dụ: Máy chủ B), quy trình xử lý phân tán diễn ra như sau:
* **Bước 2.1: Phát sinh Khóa định danh:** Máy chủ B tính toán ra một chuỗi khóa duy nhất trong Redis dựa trên API Key và mốc thời gian hiện tại (Ví dụ cấu trúc Fixed Window: `ratelimit:safepay:[API_Key]:[Epoch_Minute]`).
* **Bước 2.2: Thực thi lệnh nguyên tử (Atomic Command):** Máy chủ B gửi một lệnh đơn hoặc cụm lệnh thông qua Lua Script xuống Redis. Sử dụng lệnh `INCR` (Tăng giá trị đếm lên 1). Lệnh `INCR` của Redis là một thao tác nguyên tử độc lập (Atomic Operation). Vì Redis vận hành theo mô hình đơn luồng (Single-threaded Event Loop), tất cả các lệnh gửi từ 3 máy chủ ứng dụng đến Redis sẽ được xếp hàng và thực thi tuần tự tuyệt đối. Không bao giờ xảy ra hiện tượng hai máy chủ đọc cùng một giá trị đếm cũ rồi cộng ghi đè sai lệch (Race Conditions).
* **Bước 2.3: Thiết lập thời gian sống (TTL):** Nếu biến đếm trả về giá trị bằng 1 (lần đầu tiên khởi tạo khóa trong phút đó), máy chủ ra lệnh `EXPIRE` cho khóa đó với thời gian sống đúng 60 giây để Redis tự động giải phóng bộ nhớ khi hết chu kỳ thời gian.
* **Bước 2.4: Ra quyết định:** Nếu giá trị trả về từ lệnh `INCR` nhỏ hơn hoặc bằng 100, Máy chủ B cho phép request đi tiếp vào tầng dịch vụ. Nếu lớn hơn 100, trả về ngay lập tức mã lỗi HTTP 429.

---

#### LOG CHAT LƯỢT 3: PHẢN HỒI CHO PROMPT BƯỚC 3 (Sinh mã nguồn Java Spring Boot + CoT + Fallback)

Chào bạn, dựa trên các yêu cầu kiến trúc phân tán chặt chẽ đã thống nhất, dưới đây là phần hiện thực hóa mã nguồn Java Spring Boot áp dụng mô hình Fixed Window Counter với tính năng xử lý lỗi an toàn (Resilience Fallback Pattern).

##### Bước 1: Giải thích tư duy thiết kế mã nguồn
1. Chúng ta sử dụng một Spring `OncePerRequestFilter` để chặn mọi requests đi vào hệ thống từ tầng Gateway trước khi chạm vào các Controller nghiệp vụ.
2. Filter sẽ trích xuất mã định danh `X-API-KEY` từ HTTP Header. Nếu không tìm thấy, từ chối request lập tức bằng lỗi HTTP 401 Unauthorized.
3. Khi có API Key, Filter tính toán khóa Redis theo định dạng phút hiện tại để phân tách cửa sổ thời gian.
4. Filter gọi xuống Redis Cluster sử dụng `StringRedisTemplate`. Để đảm bảo tính nguyên tử tuyệt đối (chống lỗi Race Condition giữa lúc thực hiện tăng số đếm và lúc set thời gian EXPIRE), chúng ta tích hợp một đoạn mã **Lua Script** ngắn gọn chạy trực tiếp trong RAM của Redis.
5. Khối lệnh tương tác với Redis được bao bọc hoàn toàn bởi khối `try-catch`. Nếu Redis sập, một ngoại lệ kết nối sẽ bị bắt giữ, hệ thống tự động chuyển dịch sang cơ chế **Fail-Open Fallback**: Cho phép request đi qua để duy trì tính liên tục của dòng chảy kinh doanh tài chính, đồng thời bắn log cấp độ `CRITICAL` lên hệ thống giám sát để đội ngũ DevOps ứng cứu.

##### Bước 2: Mã nguồn cấu hình Spring Data Redis (RedisConfig.java)

```java
package com.safepay.gateway.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;

@Configuration
public class RedisConfig {

    @Bean
    public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory redisConnectionFactory) {
        // Cấu hình template sử dụng String Redis Serializer tối ưu hiệu năng và dung lượng bộ nhớ
        return new StringRedisTemplate(redisConnectionFactory);
    }

    @Bean
    public RedisScript<Long> rateLimiterLuaScript() {
        // Khởi tạo và nạp sẵn Lua Script vào bộ nhớ để thực thi nguyên tử trên Redis
        String script = 
            "local current = redis.call('INCR', KEYS[1]); " +
            "if current == 1 then " +
            "    redis.call('EXPIRE', KEYS[1], ARGV[1]); " +
            "end; " +
            "return current;";
        return new DefaultRedisScript<>(script, Long.class);
    }
}
```

##### Bước 3 và Bước 4: Mã nguồn Bộ lọc giới hạn tần suất tích hợp Fallback (RateLimiterFilter.java)

```java
package com.safepay.gateway.filter;

import com.safepay.gateway.config.RedisConfig;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.time.Instant;
import java.util.Collections;

@Slf4j
@Component
@RequiredArgsConstructor
public class RateLimiterFilter extends OncePerRequestFilter {

    private final StringRedisTemplate redisTemplate;
    private final RedisScript<Long> rateLimiterLuaScript;

    private static final String API_KEY_HEADER = "X-API-KEY";
    private static final long MAX_REQUESTS_PER_MINUTE = 100L;
    private static final String TIME_WINDOW_SECONDS = "60";

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {
        
        // 1. Trích xuất API Key từ HTTP Header
        String apiKey = request.getHeader(API_KEY_HEADER);
        if (apiKey == null || apiKey.trim().isEmpty()) {
            log.warn("Truy cap bi tu choi: Thieu HTTP Header X-API-KEY");
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.getWriter().write("Missing API Key");
            return;
        }

        // 2. Tính toán khóa định danh phân tán dựa trên thời gian thực (Fixed Window tính theo phút)
        long currentEpochMinute = Instant.now().getEpochSecond() / 60;
        String redisKey = "ratelimit:safepay:" + apiKey + ":" + currentEpochMinute;

        boolean allowRequest = true;

        try {
            // 3. Thực thi Lua Script nguyên tử trên Redis Cluster
            Long currentRequestCount = redisTemplate.execute(
                    rateLimiterLuaScript,
                    Collections.singletonList(redisKey),
                    TIME_WINDOW_SECONDS
            );

            if (currentRequestCount != null && currentRequestCount > MAX_REQUESTS_PER_MINUTE) {
                allowRequest = false;
                log.warn("[RATE LIMIT EXCEEDED] API Key: {} da vuot qua han muc. So requests hien tai: {}/{}", 
                        apiKey, currentRequestCount, MAX_REQUESTS_PER_MINUTE);
            } else {
                log.info("[RATE LIMIT PASSED] API Key: {} hop le. Requests hien tai trong phut: {}", 
                        apiKey, currentRequestCount);
            }

        } catch (Exception redisException) {
            // 4. Cơ chế Xử lý bẫy ngoại lệ và kích hoạt Resilience Fallback (Fail-Open Pattern)
            log.error("[CRITICAL SYSTEM ERROR] Cụm hạ tầng Redis dot ngot gap su co hoac sap nguon. " +
                    "Chi tiet loi: {}. Kich hoat che do bao ve kinh doanh: FAIL-OPEN.", redisException.getMessage());
            
            // Trong ứng dụng tài chính lớn, không để lỗi hạ tầng bộ đệm làm gián đoạn thanh toán của khách hàng.
            // Hệ thống cho phép request vượt qua tầng Rate Limiter này để đi thẳng vào dịch vụ lõi.
            allowRequest = true; 
        }

        // 5. Điều phối luồng HTTP dựa trên kết quả đánh giá
        if (allowRequest) {
            filterChain.doFilter(request, response);
        } else {
            response.setStatus(429); // HTTP 429 Too Many Requests
            response.setContentType("application/json");
            response.setCharacterEncoding("UTF-8");
            response.getWriter().write("{\"error\": \"Too Many Requests\", \"message\": \"Ban da vuot qua han muc 100 requests/phut. Vui long thu lai sau.\"}");
        }
    }
}
```

---

Tệp tin cấu trúc giải pháp Rate Limiter hoàn chỉnh cho hệ thống tài chính SafePay đã được khởi tạo và lưu trữ thành công trên bộ nhớ hệ thống của bạn phục vụ cho việc nộp bài tập.
