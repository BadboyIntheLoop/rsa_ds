# Báo Cáo: Tìm Hiểu Chữ Ký Số RSA - Nguyễn Tất Chung

## Mục Lục
- [Báo Cáo: Tìm Hiểu Chữ Ký Số RSA - Nguyễn Tất Chung](#báo-cáo-tìm-hiểu-chữ-ký-số-rsa---nguyễn-tất-chung)
  - [Mục Lục](#mục-lục)
  - [1. Giới thiệu về chữ ký số](#1-giới-thiệu-về-chữ-ký-số)
    - [1.1. Định nghĩa](#11-định-nghĩa)
    - [1.2. Nguyên lý và tính chất](#12-nguyên-lý-và-tính-chất)
  - [2. Cơ Sở Lý Thuyết](#2-cơ-sở-lý-thuyết)
    - [2.1. Khái Niệm Cơ Bản Về Mã Hóa Bất Đối Xứng](#21-khái-niệm-cơ-bản-về-mã-hóa-bất-đối-xứng)
    - [2.2. Nguyên lý của RSA](#22-nguyên-lý-của-rsa)
      - [Nguyên lý cơ bản của RSA](#nguyên-lý-cơ-bản-của-rsa)
      - [Tạo khóa](#tạo-khóa)
      - [Mã hóa](#mã-hóa)
      - [Giải mã](#giải-mã)
    - [2.3. Ví dụ minh họa](#23-ví-dụ-minh-họa)
  - [3. Ưu Điểm Và Nhược Điểm Của Chữ Ký Số RSA](#3-ưu-điểm-và-nhược-điểm-của-chữ-ký-số-rsa)
    - [3.1. Ưu Điểm](#31-ưu-điểm)
    - [3.2. Nhược Điểm](#32-nhược-điểm)
    - [3.3. So Sánh Với Các Thuật Toán Khác](#33-so-sánh-với-các-thuật-toán-khác)
    - [3.4. Tối Ưu Hóa Và Cải Tiến](#34-tối-ưu-hóa-và-cải-tiến)
  - [4. Ứng Dụng Thực Tế](#4-ứng-dụng-thực-tế)
    - [4.1. Trong An Ninh Mạng](#41-trong-an-ninh-mạng)
    - [4.2. Trong Tài Chính Và Thương Mại Điện Tử](#42-trong-tài-chính-và-thương-mại-điện-tử)
    - [4.3. Trong Phần Mềm Và Hệ Thống](#43-trong-phần-mềm-và-hệ-thống)
    - [4.4. Các Trường Hợp Thực Tế](#44-các-trường-hợp-thực-tế)
    - [4.5. Thách Thức Và Xu Hướng Tương Lai](#45-thách-thức-và-xu-hướng-tương-lai)
    - [4.6. Ví Dụ Thực Tế Hiện Đại](#46-ví-dụ-thực-tế-hiện-đại)
  - [5. Kết Luận](#5-kết-luận)
  - [6. Tài Liệu Tham Khảo](#6-tài-liệu-tham-khảo)


## 1. Giới thiệu về chữ ký số

### 1.1. Định nghĩa

Chữ ký số là một phương pháp toán học được sử dụng để xác minh tính xác thực của các thông điệp hoặc tài liệu điện tử. Một chữ ký số hợp lệ mang lại sự tin tưởng cho người nhận rằng thông điệp thực sự đến từ người gửi mà họ biết, đồng thời đảm bảo rằng nội dung thông điệp không bị giả mạo hay thay đổi trong quá trình truyền tải. Không giống như chữ ký tay trên giấy, chữ ký số được liên kết toán học với nội dung của thông điệp, khiến việc giả mạo trở nên cực kỳ khó khăn. Chữ ký số là một phần của hệ thống mã hóa khóa công khai, được ứng dụng rộng rãi trong phân phối phần mềm, giao dịch tài chính, quản lý hợp đồng, và các trường hợp khác yêu cầu phát hiện hành vi giả mạo hoặc can thiệp.

Quá trình chữ ký số thường kết hợp với hàm băm (hash function) như SHA-256 hoặc SHA-3. Hàm băm tạo ra một giá trị cố định (digest) từ dữ liệu bất kỳ kích thước nào, và digest này được ký thay vì toàn bộ dữ liệu để tiết kiệm tài nguyên. Các hàm băm phải có tính chất chống trùng lặp (collision resistance) để tránh bị tấn công.

Chữ ký số được sử dụng rộng rãi trong các tiêu chuẩn như PKI (Public Key Infrastructure), nơi các chứng chỉ số (digital certificates) được cấp bởi các cơ quan đáng tin cậy (Certificate Authorities - CA) để liên kết khóa công khai với danh tính thực tế. Ngoài ra, nó còn thường được sử dụng để triển khai chữ ký điện tử, mặc dù không phải mọi chữ ký điện tử đều sử dụng chữ ký số. Ví dụ, một chữ ký điện tử có thể là bất kỳ dữ liệu điện tử nào mang ý định ký kết, nhưng chỉ chữ ký số dựa trên các thuật toán mã hóa như RSA mới đảm bảo tính bảo mật và không thể giả mạo. Báo cáo này sẽ tập trung vào chữ ký số RSA, một trong những phương pháp lâu đời và được sử dụng rộng rãi nhất.

### 1.2. Nguyên lý và tính chất

Chữ ký số  cơ bản là một cơ chế mã hóa sử dụng để xác thực danh tính của người gửi và đảm bảo tính toàn vẹn của dữ liệu. Không giống như chữ ký tay, chữ ký số dựa trên toán học và không thể bị giả mạo nếu khóa riêng được giữ bí mật.

**Các yêu cầu chính của chữ ký số bao gồm:**
- **Tính toàn vẹn (Integrity)**: Đảm bảo dữ liệu không bị thay đổi trong quá trình truyền. Bất kỳ sửa đổi nào cũng làm chữ ký không hợp lệ.
- **Tính xác thực (Authentication)**: Xác minh rằng dữ liệu đến từ nguồn đúng, dựa trên khóa công khai.
- **Tính không chối bỏ (Non-repudiation)**: Người gửi không thể phủ nhận việc đã gửi dữ liệu, vì chỉ họ có khóa riêng để tạo chữ ký.

**Các yêu cầu chính của chữ ký số bao gồm:**
- **Tính toàn vẹn (Integrity)**: Đảm bảo dữ liệu không bị thay đổi trong quá trình truyền. Bất kỳ sửa đổi nào cũng làm chữ ký không hợp lệ.
- **Tính xác thực (Authentication)**: Xác minh rằng dữ liệu đến từ nguồn đúng, dựa trên khóa công khai.
- **Tính không chối bỏ (Non-repudiation)**: Người gửi không thể phủ nhận việc đã gửi dữ liệu, vì chỉ họ có khóa riêng để tạo chữ ký.

**Một kỹ thuật chữ ký số bao gồm ba thuật toán chính:**

- **Thuật toán tạo khóa (Key Generation)**: Thuật toán này chọn ngẫu nhiên một khóa riêng ($sk$) từ tập hợp các khóa riêng có thể có, và tạo ra một khóa công khai ($pk$) tương ứng.
- **Thuật toán ký (Signing)**: Với đầu vào là thông điệp ($x$) và khóa riêng ($sk$), thuật toán này tạo ra một thẻ (tag, $t$), tức là chữ ký số.
- **Thuật toán xác thực (Verification)**: Với đầu vào là thông điệp ($x$), khóa công khai ($pk$), và thẻ ($t$), thuật toán này xác định xem chữ ký có hợp lệ hay không, trả về "accepted" hoặc "rejected".

**Hai tính chất cơ bản:**

1. **Tính đúng đắn (Correctness):** Chữ ký được tạo bởi thuật toán ký với một khóa riêng phải vượt qua thuật toán xác minh với khóa công khai tương ứng.
2. **Tính an toàn (Security - Existential Unforgeability under Chosen-Message Attack, hoặc EUF-CMA):** Việc tạo ra một chữ ký hợp lệ cho một bên mà không biết khóa riêng của bên đó phải là bất khả thi về mặt tính toán.

**Một cách chính thức**, một lược đồ chữ ký số là một bộ ba thuật toán thời gian đa thức xác suất, $ (G, S, V) $, thỏa mãn:

- $ G $ (tạo khóa) tạo ra một khóa công khai $ (pk) $ và một khóa riêng tương ứng $ (sk) $, trên đầu vào $ 1^n $, trong đó $ n $ là tham số bảo mật.
- $ S $ (ký) trả về một thẻ, $ t $, trên các đầu vào: khóa riêng $ (sk) $ và một chuỗi $ (x) $.
- $ V $ (xác minh) trả về "chấp nhận" hoặc "từ chối" trên các đầu vào: khóa công khai $ (pk) $, một chuỗi $ (x) $, và một thẻ $ (t) $.

Ở đây $ 1^n $ đề cập đến một số nhị phân trong formalism của lý thuyết độ phức tạp tính toán.

**Để đảm bảo tính đúng đắn**, $ S $ và $ V $ phải thỏa mãn:
$$
\text{Pr} \left[ (pk, sk) \leftarrow G(1^n), V(pk, x, S(sk, x)) = \text{accepted} \right] = 1. [11]
$$

Một lược đồ chữ ký số được coi là an toàn nếu đối với mọi đối thủ không đồng nhất thời gian đa thức xác suất $ A $,
$$
\text{Pr} \left[ (pk, sk) \leftarrow G(1^n), (x, t) \leftarrow A^{S(sk, \cdot)}(pk, 1^n), x \notin Q, V(pk, x, t) = \text{accepted} \right] < \text{negl}(n),
$$
trong đó $ A^{S(sk, \cdot)} $ biểu thị rằng $ A $ có quyền truy cập vào oracles $ S(sk, \cdot) $, $ Q $ biểu thị tập hợp các truy vấn trên $ S $ được thực hiện bởi $ A $, mà biết khóa công khai $ pk $ và tham số bảo mật $ n $, và $ x \notin Q $ biểu thị rằng đối thủ có thể không trực tiếp truy vấn chuỗi $ x $ trên $ S $.

## 2. Cơ Sở Lý Thuyết

### 2.1. Khái Niệm Cơ Bản Về Mã Hóa Bất Đối Xứng

Mã hóa bất đối xứng, còn gọi là mã hóa khóa công khai (public-key cryptography), là một phương pháp mã hóa sử dụng hai khóa riêng biệt: khóa công khai (public key) và khóa riêng (private key). Khóa công khai có thể được chia sẻ công khai cho bất kỳ ai, trong khi khóa riêng chỉ được giữ bí mật bởi chủ sở hữu.

Sự khác biệt chính so với mã hóa đối xứng (symmetric cryptography) là ở mã hóa đối xứng, cả mã hóa và giải mã đều sử dụng cùng một khóa duy nhất, đòi hỏi phải trao đổi khóa an toàn trước khi giao tiếp. Điều này có thể dẫn đến rủi ro nếu kênh trao đổi khóa bị tấn công. Ngược lại, mã hóa bất đối xứng giải quyết vấn đề này bằng cách cho phép mã hóa dữ liệu bằng khóa công khai mà không cần chia sẻ khóa riêng. Ví dụ, trong giao tiếp an toàn, người gửi có thể mã hóa thông điệp bằng khóa công khai của người nhận, và chỉ người nhận mới có thể giải mã bằng khóa riêng của mình.

Mã hóa bất đối xứng không chỉ dùng cho việc mã hóa dữ liệu mà còn cho chữ ký số, nơi vai trò của khóa được đảo ngược: khóa riêng dùng để "ký" (mã hóa), và khóa công khai dùng để xác thực (giải mã). Điều này đảm bảo rằng chỉ chủ sở hữu khóa riêng mới có thể tạo chữ ký, nhưng bất kỳ ai cũng có thể xác thực nó. Các thuật toán bất đối xứng phổ biến bao gồm RSA, DSA và ECC, với RSA là một trong những thuật toán đầu tiên và được sử dụng rộng rãi nhất.

**Hình 1** dưới đây là ví dụ về bản tin được ký số bằng khóa riêng của Alice nhưng bản tin bản thân nó không được mã hóa. Alice sẽ ký số bản tin với khóa riêng và sau đó bằng việc sử dụng khóa công khai của Alice, Bob có thể  xác nhận được bản tin Alice gửi đi có bị chỉnh sửa hay không

![AsymKey1](./imgs/Private_key_signing.svg)
<center>Hình 1: Chữ ký số: mã hóa bất đối xứng</center>


**Hình 2** mình họa cơ chế trao đổi khóa Diffie–Hellman. Mỗi bên tạo ra một cặp khóa công khai/riêng tư và phân phối khóa công khai của cặp. Sau khi có được một bản sao xác thực ( bưới này là rất quan trọng) của các khóa công khai của nhau, Alice và Bob có thể tính toán ngoại tuyến một bí được chia sẻ. Bí mật được chia sẻ có thể được sử dụng, chẳng hạn, làm chìa khóa cho một mật mã đối xứng.

![AsymKey2](./imgs/Public_key_shared_secret.svg)
<center>Hình 2: Cơ chế trao đổi khóa Diffie–Hellman</center>

### 2.2. Nguyên lý của RSA

#### Nguyên lý cơ bản của RSA

Thuật toán RSA bao gồm bốn bước: **tạo khóa**, **phân phối khóa**, **hoạt động khóa công khai** (dùng để mã hóa hoặc xác minh chữ ký), và **hoạt động khóa bí mật** (dùng để giải mã hoặc ký thông điệp).

Một nguyên lý cơ bản đằng sau RSA là nhận định rằng có thể tìm thấy ba số nguyên dương rất lớn $e$, $d$, và $n$, sao cho với tất cả các số nguyên $x$ (với $0 \leq x < n$), cả $(x^e)^d$ và $x$ đều cho cùng một số dư khi chia cho $n$ (tức là chúng đồng dư modulo $n$):
$$
(x^e)^d \equiv x \pmod{n}.
$$

Tuy nhiên, khi chỉ biết $e$ và $n$, việc tính căn bậc $e$-th modulo $n$ là không khả thi, nghĩa là, với một số ngẫu nhiên $y$ (với $0 \leq y < n$), việc tìm $x$ sao cho $x^e \equiv y \pmod{n}$ là cực kỳ khó khăn.

Các số nguyên $n$ và $e$ tạo thành **khóa công khai**, trong khi $d$ là **khóa bí mật**. Lũy thừa modulo theo lũy thừa của $e$ được sử dụng trong mã hóa và xác minh chữ ký, trong khi lũy thừa modulo theo lũy thừa của $d$ được sử dụng trong giải mã và ký thông điệp.

#### Tạo khóa

Quá trình tạo khóa trong RSA bao gồm việc tạo ra một cặp khóa: **khóa công khai** (dùng để mã hóa) và **khóa bí mật** (dùng để giải mã). Các bước cụ thể như sau:

1. **Chọn hai số nguyên tố lớn**: Chọn hai số nguyên tố ngẫu nhiên và khác nhau, $p$ và $q$. Hai số này nên có kích thước tương đương (về số chữ số hoặc bit) để đảm bảo tính bảo mật, vì nếu một số quá nhỏ, nó có thể dễ dàng bị phân tích để phá mã. Các số này thường được chọn bằng các thuật toán kiểm tra nguyên tố, chẳng hạn như kiểm tra Miller-Rabin.

2. **Tính mô-đun**: Tính $n = p \cdot q$. Giá trị $n$ được gọi là **mô-đun** và được sử dụng trong cả khóa công khai và khóa bí mật. Độ dài của $n$ (tính bằng bit) quyết định mức độ bảo mật của hệ thống; ví dụ, các hệ thống hiện đại thường sử dụng $n$ có độ dài 2048 hoặc 4096 bit.

3. **Tính hàm Euler phi**: Tính $\phi(n) = (p-1) \cdot (q-1)$. Hàm $\phi(n)$ (hay còn gọi là hàm totient của Euler) đếm số lượng các số nguyên dương nhỏ hơn $n$ và nguyên tố cùng nhau với $n$. Vì $p$ và $q$ là số nguyên tố, $\phi(n)$ được tính đơn giản như trên.

4. **Chọn số mũ công khai**: Chọn một số nguyên $e$ sao cho $1 < e < \phi(n)$ và $e$ nguyên tố cùng nhau với $\phi(n)$, tức là $\gcd(e, \phi(n)) = 1$. Giá trị $e$ phổ biến nhất là $e = 65537$ (tương đương $2^{16} + 1$), vì nó là một số nguyên tố cung cấp sự cân bằng giữa hiệu suất tính toán (do có ít bit 1 trong biểu diễn nhị phân) và bảo mật.

5. **Tính số mũ bí mật**: Tìm $d$ sao cho $d \cdot e \equiv 1 \pmod{\phi(n)}$. Điều này có nghĩa là $d$ là **nghịch đảo modulo** của $e$ đối với $\phi(n)$. Giá trị $d$ có thể được tính bằng **thuật toán Euclid mở rộng**. Trong thực tế, $d$ thường lớn và được giữ bí mật.

6. **Khóa công khai và khóa bí mật**: 
   - **Khóa công khai** là cặp $(e, n)$, được công khai để bất kỳ ai cũng có thể sử dụng để mã hóa thông điệp.
   - **Khóa bí mật** là cặp $(d, n)$, chỉ được biết bởi người nhận và dùng để giải mã.

Trong thực tế, các số $p$ và $q$ phải lớn để tránh tấn công brute-force.

#### Mã hóa

Để mã hóa một thông điệp $m$, thông điệp này phải được biểu diễn dưới dạng một số nguyên sao cho $0 \leq m < n$. Nếu thông điệp gốc là văn bản, nó sẽ được chuyển đổi thành số (ví dụ, sử dụng bảng mã ASCII hoặc các lược đồ mã hóa khác). Quá trình mã hóa như sau:

- Sử dụng khóa công khai $(e, n)$, tính **văn bản mã hóa** $c$ theo công thức:
  $$
  c = m^e \pmod{n}.
  $$

  Giá trị $c$ là kết quả của việc nâng $m$ lên lũy thừa $e$ và lấy dư khi chia cho $n$. Văn bản mã hóa $c$ sau đó được gửi đến người nhận.

#### Giải mã

Để giải mã văn bản mã hóa $c$, người nhận sử dụng khóa bí mật $(d, n)$:

- Tính thông điệp ban đầu $m$ bằng công thức:
  $$
  m = c^d \pmod{n}.
  $$
  Do $d$ là nghịch đảo modulo của $e$ đối với $\phi(n)$, ta có:
  $$
  c^d = (m^e)^d = m^{e \cdot d} \equiv m \pmod{n},
  $$
  vì $e \cdot d \equiv 1 \pmod{\phi(n)}$. Điều này đảm bảo rằng thông điệp gốc $m$ được khôi phục chính xác từ $c$.

### 2.3. Ví dụ minh họa

Dưới đây là một ví dụ đơn giản để minh họa quá trình RSA với các số nhỏ (trong thực tế, các số lớn hơn nhiều được sử dụng để đảm bảo bảo mật):

1. **Chọn số nguyên tố**: Lấy $p = 61$ và $q = 53$.
2. **Tính mô-đun**: $n = 61 \cdot 53 = 3233$.
3. **Tính hàm Euler phi**: $\phi(n) = (61-1) \cdot (53-1) = 60 \cdot 52 = 3120$.
4. **Chọn số mũ công khai**: Chọn $e = 17$ (kiểm tra $\gcd(17, 3120) = 1$, nghĩa là 17 nguyên tố cùng nhau với 3120).
5. **Tính số mũ bí mật**: Tìm $d$ sao cho $17 \cdot d \equiv 1 \pmod{3120}$. Sử dụng thuật toán Euclid mở rộng, ta được $d = 2753$.
6. **Khóa công khai và khóa bí mật**:
   - Khóa công khai: $(e, n) = (17, 3233)$.
   - Khóa bí mật: $(d, n) = (2753, 3233)$.

**Mã hóa**: Giả sử thông điệp là $m = 123$. Sử dụng khóa công khai $(17, 3233)$:
- Tính $c = 123^{17} \pmod{3233}$. Kết quả là $c = 855$.

**Giải mã**: Với văn bản mã hóa $c = 855$, sử dụng khóa bí mật $(2753, 3233)$:
- Tính $m = 855^{2753} \pmod{3233}$. Kết quả là $m = 123$, khôi phục đúng thông điệp gốc.

Lưu ý: Các phép tính lũy thừa lớn như $123^{17}$ hoặc $855^{2753}$ được thực hiện hiệu quả bằng cách sử dụng **thuật toán bình phương và nhân** (square-and-multiply) để tính lũy thừa modulo.

## 3. Ưu Điểm Và Nhược Điểm Của Chữ Ký Số RSA

### 3.1. Ưu Điểm

- **Bảo mật cao**: Dựa trên bài toán phân tích thừa số nguyên tố, rất khó để phá với khóa đủ lớn (2048 bit hoặc hơn).
- **Hỗ trợ rộng rãi**: Được tích hợp trong nhiều hệ thống và thư viện (OpenSSL, Java, Python).
- **Tích hợp tốt với PKI**: Phù hợp cho các hệ thống chứng chỉ số như SSL/TLS.
- **Tính linh hoạt**: Có thể sử dụng cho cả mã hóa và ký số, làm tăng tính đa năng trong các ứng dụng.

### 3.2. Nhược Điểm

- **Hiệu suất thấp**: Độ dài khóa lớn dẫn đến thời gian tính toán lâu hơn so với ECDSA.
- **Rủi ro lượng tử**: Máy tính lượng tử có thể phá vỡ RSA trong tương lai nhờ thuật toán Shor.
- **Lỗ hổng nếu triển khai sai**: Ví dụ, tấn công Bleichenbacher nếu không sử dụng padding đúng cách, hoặc tấn công dựa trên thời gian nếu không tối ưu hóa hiệu suất.
- **Quản lý khóa phức tạp**: Việc tạo và bảo mật cặp khóa lớn đòi hỏi cơ sở hạ tầng mạnh mẽ.

### 3.3. So Sánh Với Các Thuật Toán Khác

So với DSA và ECDSA, RSA yêu cầu khóa dài hơn, dẫn đến hiệu suất thấp hơn nhưng dễ triển khai hơn. ECDSA có ưu thế về tốc độ và kích thước khóa nhỏ hơn. Trong khi đó, DSA lại giới hạn kích thước khóa và không linh hoạt như RSA trong một số trường hợp.

### 3.4. Tối Ưu Hóa Và Cải Tiến

Để giảm thiểu nhược điểm, RSA có thể được kết hợp với các thuật toán đối xứng (như AES) trong chế độ hybrid, nơi RSA chỉ dùng để trao đổi khóa. Ngoài ra, sử dụng padding an toàn như RSA-PSS cũng giúp tăng cường bảo mật.

## 4. Ứng Dụng Thực Tế

### 4.1. Trong An Ninh Mạng

RSA được sử dụng rộng rãi trong giao thức SSL/TLS để ký chứng chỉ số, đảm bảo an toàn cho các trang web HTTPS. Nó cũng được áp dụng trong VPN và các hệ thống mã hóa email như PGP.

### 4.2. Trong Tài Chính Và Thương Mại Điện Tử

Chữ ký số RSA được dùng để ký hóa đơn điện tử, giao dịch ngân hàng trực tuyến và xác thực danh tính trong các hệ thống như eID. Ngoài ra, nó hỗ trợ bảo mật trong thanh toán trực tuyến như PayPal hoặc các ví điện tử.

### 4.3. Trong Phần Mềm Và Hệ Thống

Ký mã phần mềm (code signing) sử dụng RSA để đảm bảo phần mềm không bị giả mạo, ví dụ như trong các ứng dụng của Microsoft hay Apple. Nó cũng được dùng trong hệ thống cập nhật phần mềm để xác minh tính toàn vẹn.

### 4.4. Các Trường Hợp Thực Tế

- **Hệ thống chính phủ**: Việt Nam sử dụng chữ ký số RSA trong các dịch vụ công như khai thuế điện tử, nộp hồ sơ trực tuyến và các giao dịch hành chính công.
- **Blockchain**: Mặc dù Bitcoin chủ yếu dùng ECDSA, RSA vẫn được nghiên cứu trong một số ứng dụng blockchain như ký hợp đồng thông minh hoặc xác thực giao dịch đặc thù.

### 4.5. Thách Thức Và Xu Hướng Tương Lai

Sự phát triển của máy tính lượng tử đòi hỏi các thuật toán hậu lượng tử (post-quantum cryptography). RSA cần được thay thế hoặc cải tiến để duy trì tính bảo mật, với các ứng viên như lattice-based cryptography hoặc code-based cryptography đang được xem xét. Ngoài ra, việc chuẩn hóa các tiêu chuẩn mới từ NIST cũng là một xu hướng quan trọng.

### 4.6. Ví Dụ Thực Tế Hiện Đại

Tính đến ngày 08/09/2025, RSA vẫn là nền tảng trong nhiều hệ thống lớn như hệ thống ngân hàng trực tuyến tại Việt Nam (VD: Vietcombank) và các nền tảng thương mại điện tử (VD: Shopee, Lazada) để đảm bảo giao dịch an toàn. Tuy nhiên, nhiều tổ chức đã bắt đầu thử nghiệm kết hợp RSA với các thuật toán lượng tử chống chịu để chuẩn bị cho tương lai.

## 5. Kết Luận

Chữ ký số RSA là một công cụ mạnh mẽ trong việc đảm bảo an toàn thông tin, nhờ vào cơ chế mã hóa bất đối xứng và tính toán học vững chắc. Tuy nhiên, với sự phát triển của công nghệ, đặc biệt là máy tính lượng tử, RSA cần được sử dụng với khóa dài hơn và kết hợp với các tiêu chuẩn hiện đại như RSA-PSS. Báo cáo khuyến nghị tiếp tục nghiên cứu các thuật toán hậu lượng tử để thay thế RSA trong tương lai. RSA vẫn là một nền tảng quan trọng trong an ninh mạng, nhưng cần được cập nhật để đối phó với các mối đe dọa mới.

## 6. Tài Liệu Tham Khảo

1. Stallings, W. (2017). *Cryptography and Network Security: Principles and Practice*. Pearson.
2. Rivest, R. L., Shamir, A., & Adleman, L. (1978). A method for obtaining digital signatures and public-key cryptosystems. *Communications of the ACM*, 21(2), 120-126.
3. NIST. (2023). Digital Signature Standard (DSS). FIPS PUB 186-5. Truy cập tại: https://www.nist.gov.
4. PKCS#1: RSA Cryptography Standard. RSA Laboratories. Truy cập tại: https://www.rsa.com.
5. Menezes, A. J., Van Oorschot, P. C., & Vanstone, S. A. (1996). *Handbook of Applied Cryptography*. CRC Press.
6. Digital signature. (2025). Wikipedia. Truy cập tại: https://en.wikipedia.org/wiki/Digital_signature.