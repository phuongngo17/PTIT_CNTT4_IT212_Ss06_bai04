# 1. Phân tích yêu cầu và lý do cần Prompt học kỹ thuật nâng cao

Trong hệ thống SpeedyCart, sau khi khách hàng đặt hàng thành công:

Luồng hiện tại:

<pre class="overflow-visible! px-0!" data-start="246" data-end="335"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User</span><br/><span> |</span><br/><span>Checkout</span><br/><span> |</span><br/><span>Order Service</span><br/><span> |</span><br/><span>Delivery API</span><br/><span> |</span><br/><span>Giao Hàng / Viettel Post</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

Nếu gọi API vận chuyển theo cách đồng bộ:

<pre class="overflow-visible! px-0!" data-start="380" data-end="421"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">deliveryApi</span><span class="ͼv">.</span><span class="ͼ11">createShipment</span><span>();</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Thread phải chờ:

* API đối tác phản hồi.
* Network delay.
* Timeout.

Khi có 10.000 người đặt hàng cùng lúc:

* Nhiều Thread bị block.
* Tốn RAM.
* Server dễ quá tải.

Giải pháp:

Sử dụng:

* Spring WebFlux.
* WebClient.
* Reactive Programming.

Tuy nhiên WebClient là kiến thức nâng cao, nên prompt cần yêu cầu AI:

1. Giải thích từ dễ đến khó (**Level-based Explanation**).
2. So sánh công nghệ cũ và mới (**Comparative Analysis**).
3. Sinh code thực tế (**Practical Examples**).

---

# 2. Prompt học tập kiến thức kỹ thuật nâng cao

<pre class="overflow-visible! px-0!" data-start="961" data-end="2710"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Bạn hãy đóng vai trò là một Senior System Architect và Technical Trainer có kinh nghiệm xây dựng hệ thống Spring Boot Enterprise.</span><br/><br/><span>Tôi đang phát triển hệ thống thương mại điện tử SpeedyCart.</span><br/><br/><span>Sau khi Order được tạo thành công, hệ thống cần gửi thông tin đơn hàng sang hệ thống vận chuyển bên thứ ba:</span><br/><br/><span>- Giao Hàng Nhanh.</span><br/><span>- Viettel Post.</span><br/><br/><span>Yêu cầu:</span><br/><br/><span>Không được làm chậm request chính của người dùng.</span><br/><br/><span>Cần sử dụng:</span><br/><br/><span>Spring WebFlux WebClient.</span><br/><br/><span>Hãy hướng dẫn tôi theo 3 phần:</span><br/><br/><br/><span>========================</span><br/><br/><span>PHẦN 1: LEVEL-BASED EXPLANATION</span><br/><br/><br/><span>Giải thích WebClient và cơ chế Asynchronous/Non-blocking.</span><br/><br/><br/><span>Cấp độ 1:</span><br/><span>Cho người mới.</span><br/><br/><span>Dùng phép ẩn dụ đời thực:</span><br/><br/><span>Ví dụ:</span><br/><span>- Đặt món ăn ở nhà hàng.</span><br/><span>- Nhân viên nhận order.</span><br/><span>- Không cần đứng chờ món.</span><br/><br/><br/><span>Cấp độ 2:</span><br/><span>Cho Senior Developer.</span><br/><br/><span>Giải thích chuyên sâu:</span><br/><br/><span>- Event Loop.</span><br/><span>- Reactive Streams.</span><br/><span>- Publisher.</span><br/><span>- Subscriber.</span><br/><span>- Mono.</span><br/><span>- Flux.</span><br/><span>- Backpressure.</span><br/><br/><br/><span>========================</span><br/><br/><br/><span>PHẦN 2: COMPARATIVE ANALYSIS</span><br/><br/><br/><span>Tạo bảng so sánh:</span><br/><br/><span>RestTemplate vs WebClient</span><br/><br/><br/><span>Tiêu chí:</span><br/><br/><span>- Blocking/Non-blocking.</span><br/><span>- Thread usage.</span><br/><span>- RAM consumption.</span><br/><span>- Khả năng xử lý 10.000 request đồng thời.</span><br/><span>- Connection management.</span><br/><span>- Khả năng scale.</span><br/><br/><br/><span>Giải thích khi nào nên dùng mỗi loại.</span><br/><br/><br/><span>========================</span><br/><br/><br/><span>PHẦN 3: PRACTICAL IMPLEMENTATION</span><br/><br/><br/><span>Sinh code Spring Boot:</span><br/><br/><br/><span>Tạo class:</span><br/><br/><span>DeliveryIntegrationService</span><br/><br/><br/><span>Yêu cầu:</span><br/><br/><br/><span>1. Sử dụng:</span><br/><br/><span>WebClient</span><br/><br/><br/><span>2. Gửi POST request:</span><br/><br/><span>/shipments</span><br/><br/><br/><span>Body:</span><br/><br/><span>Thông tin Order.</span><br/><br/><br/><span>3. Cấu hình:</span><br/><br/><span>Connection Timeout = 5 giây.</span><br/><br/><br/><span>4. Retry:</span><br/><br/><span>Tự động retry 3 lần khi:</span><br/><br/><span>- Network error.</span><br/><span>- Timeout.</span><br/><br/><br/><span>5. Sau retry thất bại:</span><br/><br/><span>ném exception.</span><br/><br/><br/><span>6. Dùng:</span><br/><br/><span>@Slf4j</span><br/><br/><br/><span>để log:</span><br/><br/><br/><span>INFO:</span><br/><span>- bắt đầu gửi đơn vận chuyển.</span><br/><span>- gửi thành công.</span><br/><br/><br/><span>ERROR:</span><br/><span>- lỗi API.</span><br/><span>- retry thất bại.</span><br/><br/><br/><span>Code phải chuẩn Production Spring Boot.</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

---

# 3. Minh chứng chạy thực tế: AI Response

# PHẦN 1: Giải thích WebClient

---

# Level 1: Cho người mới

Ví dụ nhà hàng:

Cách Blocking:

<pre class="overflow-visible! px-0!" data-start="2857" data-end="2946"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Khách gọi món</span><br/><br/><span>↓</span><br/><br/><span>Ngồi chờ nhân viên làm</span><br/><br/><span>↓</span><br/><br/><span>Không làm việc khác</span><br/><br/><span>↓</span><br/><br/><span>Nhận món</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

Thread giống như khách hàng.

Trong thời gian chờ:

* Thread bị khóa.
* Không xử lý việc khác.

---

WebClient Non-blocking:

<pre class="overflow-visible! px-0!" data-start="3076" data-end="3185"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Khách gọi món</span><br/><br/><span>↓</span><br/><br/><span>Nhân viên nhận order</span><br/><br/><span>↓</span><br/><br/><span>Khách đi làm việc khác</span><br/><br/><span>↓</span><br/><br/><span>Khi món xong nhận thông báo</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

Thread không phải đứng chờ.

Nó có thể xử lý nhiều khách khác.

---

# Level 2: Cho Senior Developer

WebClient hoạt động dựa trên Reactive Programming.

Mô hình:

<pre class="overflow-visible! px-0!" data-start="3354" data-end="3428"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request</span><br/><br/><span>   |</span><br/><br/><span>Event Loop</span><br/><br/><span>   |</span><br/><br/><span>Reactive Pipeline</span><br/><br/><span>   |</span><br/><br/><span>Response</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

## Event Loop

Một thread xử lý nhiều request bằng cơ chế event.

Không tạo:

<pre class="overflow-visible! px-0!" data-start="3510" data-end="3548"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>10000 request</span><br/><br/><span>=</span><br/><br/><span>10000 thread</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

---

## Reactive Streams

Mô hình:

<pre class="overflow-visible! px-0!" data-start="3587" data-end="3623"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Publisher</span><br/><br/><span>    |</span><br/><br/><span>Subscriber</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>

Publisher phát dữ liệu.

Subscriber nhận dữ liệu khi sẵn sàng.

---

## Mono

Đại diện cho:

0 hoặc 1 kết quả.

Ví dụ:

<pre class="overflow-visible! px-0!" data-start="3748" data-end="3779"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">Mono</span><span><</span><span class="ͼ11">OrderResponse</span><span>></span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

---

## Flux

Đại diện:

nhiều dữ liệu.

Ví dụ:

<pre class="overflow-visible! px-0!" data-start="3832" data-end="3855"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">Flux</span><span><</span><span class="ͼ11">Order</span><span>></span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

---

# PHẦN 2: So sánh RestTemplate và WebClient


| Tiêu chí     | RestTemplate                  | WebClient         |
| -------------- | ----------------------------- | ----------------- |
| Kiến trúc    | Blocking                      | Non-blocking      |
| Thread         | Mỗi request giữ một thread | Dùng Event Loop  |
| RAM            | Cao                           | Thấp hơn        |
| 10.000 request | Khó scale                    | Xử lý tốt hơn |
| Response       | Chờ trả về                 | Reactive stream   |
| Hiệu năng    | Trung bình                   | Cao               |
| Phù hợp      | App nhỏ                      | Hệ thống lớn   |

---

# PHẦN 3: Code DeliveryIntegrationService

## Dependency

<pre class="overflow-visible! px-0!" data-start="4306" data-end="4491"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ13"><dependency></span><br/><br/><span>    </span><span class="ͼ13"><groupId></span><br/><span>        org.springframework.boot</span><br/><span>    </span><span class="ͼ13"></groupId></span><br/><br/><span>    </span><span class="ͼ13"><artifactId></span><br/><span>        spring-boot-starter-webflux</span><br/><span>    </span><span class="ͼ13"></artifactId></span><br/><br/><span class="ͼ13"></dependency></span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

---

# WebClientConfig.java

<pre class="overflow-visible! px-0!" data-start="4522" data-end="5032"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>@</span><span class="ͼ11">Configuration</span><br/><span class="ͼv">public</span><span> </span><span class="ͼv">class</span><span> </span><span class="ͼ11">WebClientConfig</span><span> {</span><br/><br/><br/><br/><span>@</span><span class="ͼ11">Bean</span><br/><span class="ͼv">public</span><span> </span><span class="ͼ11">WebClient</span><span> </span><span class="ͼ11">deliveryWebClient</span><span>(){</span><br/><br/><br/><span>    </span><span class="ͼ11">HttpClient</span><span> </span><span class="ͼ11">httpClient</span><span> </span><span class="ͼv">=</span><br/><span>            </span><span class="ͼ11">HttpClient</span><span class="ͼv">.</span><span class="ͼ11">create</span><span>()</span><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">responseTimeout</span><span>(</span><br/><span>                </span><span class="ͼ11">Duration</span><span class="ͼv">.</span><span class="ͼ11">ofSeconds</span><span>(</span><span class="ͼy">5</span><span>)</span><br/><span>            );</span><br/><br/><br/><br/><span>    </span><span class="ͼv">return</span><span> </span><span class="ͼ11">WebClient</span><span class="ͼv">.</span><span class="ͼ11">builder</span><span>()</span><br/><br/><span>        </span><span class="ͼv">.</span><span class="ͼ11">baseUrl</span><span>(</span><br/><span>          </span><span class="ͼz">"https://api.delivery.com"</span><br/><span>        )</span><br/><br/><span>        </span><span class="ͼv">.</span><span class="ͼ11">clientConnector</span><span>(</span><br/><span>            </span><span class="ͼv">new</span><span> </span><span class="ͼ11">ReactorClientHttpConnector</span><span>(</span><br/><span>                </span><span class="ͼ11">httpClient</span><br/><span>            )</span><br/><span>        )</span><br/><br/><span>        </span><span class="ͼv">.</span><span class="ͼ11">build</span><span>();</span><br/><br/><br/><span>}</span><br/><br/><span>}</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

---

# DeliveryIntegrationService.java

<pre class="overflow-visible! px-0!" data-start="5075" data-end="6541"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">import</span><span> </span><span class="ͼ11">lombok</span><span class="ͼv">.</span><span class="ͼ11">RequiredArgsConstructor</span><span>;</span><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">lombok</span><span class="ͼv">.</span><span class="ͼ11">extern</span><span class="ͼv">.</span><span class="ͼ11">slf4j</span><span class="ͼv">.</span><span class="ͼ11">Slf4j</span><span>;</span><br/><br/><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">org</span><span class="ͼv">.</span><span class="ͼ11">springframework</span><span class="ͼv">.</span><span class="ͼ11">stereotype</span><span class="ͼv">.</span><span class="ͼ11">Service</span><span>;</span><br/><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">org</span><span class="ͼv">.</span><span class="ͼ11">springframework</span><span class="ͼv">.</span><span class="ͼ11">web</span><span class="ͼv">.</span><span class="ͼ11">reactive</span><span class="ͼv">.</span><span class="ͼ11">function</span><span class="ͼv">.</span><span class="ͼ11">client</span><span class="ͼv">.</span><span class="ͼ11">WebClient</span><span>;</span><br/><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">reactor</span><span class="ͼv">.</span><span class="ͼ11">core</span><span class="ͼv">.</span><span class="ͼ11">publisher</span><span class="ͼv">.</span><span class="ͼ11">Mono</span><span>;</span><br/><br/><br/><span class="ͼv">import</span><span> </span><span class="ͼ11">java</span><span class="ͼv">.</span><span class="ͼ11">time</span><span class="ͼv">.</span><span class="ͼ11">Duration</span><span>;</span><br/><br/><br/><br/><span>@</span><span class="ͼ11">Service</span><br/><span>@</span><span class="ͼ11">RequiredArgsConstructor</span><br/><span>@</span><span class="ͼ11">Slf4j</span><br/><span class="ͼv">public</span><span> </span><span class="ͼv">class</span><span> </span><span class="ͼ11">DeliveryIntegrationService</span><span> {</span><br/><br/><br/><br/><span class="ͼv">private</span><span> </span><span class="ͼv">final</span><span> </span><span class="ͼ11">WebClient</span><span> </span><span class="ͼ11">deliveryWebClient</span><span>;</span><br/><br/><br/><br/><span class="ͼv">public</span><span> </span><span class="ͼ11">Mono</span><span><</span><span class="ͼ11">DeliveryResponse</span><span>> </span><span class="ͼ11">createShipment</span><span>(</span><br/><br/><span>        </span><span class="ͼ11">Order</span><span> </span><span class="ͼ11">order</span><br/><br/><span>){</span><br/><br/><br/><br/><span>    </span><span class="ͼ11">log</span><span class="ͼv">.</span><span class="ͼ11">info</span><span>(</span><br/><span>        </span><span class="ͼz">"Start sending delivery order {}"</span><span>,</span><br/><span>        </span><span class="ͼ11">order</span><span class="ͼv">.</span><span class="ͼ11">getId</span><span>()</span><br/><span>    );</span><br/><br/><br/><br/><span>    </span><span class="ͼv">return</span><span> </span><span class="ͼ11">deliveryWebClient</span><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">post</span><span>()</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">uri</span><span>(</span><span class="ͼz">"/shipments"</span><span>)</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">bodyValue</span><span>(</span><span class="ͼ11">order</span><span>)</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">retrieve</span><span>()</span><br/><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">bodyToMono</span><span>(</span><br/><span>                </span><span class="ͼ11">DeliveryResponse</span><span class="ͼv">.class</span><br/><span>            )</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">timeout</span><span>(</span><br/><span>                </span><span class="ͼ11">Duration</span><span class="ͼv">.</span><span class="ͼ11">ofSeconds</span><span>(</span><span class="ͼy">5</span><span>)</span><br/><span>            )</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">retry</span><span>(</span><span class="ͼy">3</span><span>)</span><br/><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">doOnSuccess</span><span>(</span><br/><span>                </span><span class="ͼ11">response</span><span> -></span><br/><br/><span>                </span><span class="ͼ11">log</span><span class="ͼv">.</span><span class="ͼ11">info</span><span>(</span><br/><span>                  </span><span class="ͼz">"Delivery created successfully {}"</span><span>,</span><br/><span>                  </span><span class="ͼ11">order</span><span class="ͼv">.</span><span class="ͼ11">getId</span><span>()</span><br/><span>                )</span><br/><br/><span>            )</span><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">doOnError</span><span>(</span><br/><span>                </span><span class="ͼ11">error</span><span> -></span><br/><br/><span>                </span><span class="ͼ11">log</span><span class="ͼv">.</span><span class="ͼ11">error</span><span>(</span><br/><span>                  </span><span class="ͼz">"Delivery failed {}"</span><span>,</span><br/><span>                  </span><span class="ͼ11">error</span><span class="ͼv">.</span><span class="ͼ11">getMessage</span><span>()</span><br/><span>                )</span><br/><br/><span>            )</span><br/><br/><br/><br/><span>            </span><span class="ͼv">.</span><span class="ͼ11">onErrorMap</span><span>(</span><br/><br/><span>                </span><span class="ͼ11">e</span><span> -></span><br/><br/><span>                </span><span class="ͼv">new</span><span> </span><span class="ͼ11">RuntimeException</span><span>(</span><br/><span>                  </span><span class="ͼz">"Delivery API unavailable"</span><br/><span>                )</span><br/><br/><span>            );</span><br/><br/><br/><span>}</span><br/><br/><br/><span>}</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></div></div></pre>
