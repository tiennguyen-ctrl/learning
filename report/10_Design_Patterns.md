Với mỗi design pattern trong 10 pattern, phải làm đủ 3 output:

- Ví dụ thực tế bằng hình ảnh, cách dùng unit test và code sample.

- Ví dụ thực tế trong framework, ví dụ .NET.

- Bài tập nâng cao: code và unit test.

**I. Creational Patterns (Khởi tạo)**

**1. Singleton** 

Singleton giải quyết cùng 1 lúc 2 vấn đề như sau

- Đảm bảo 1 class chỉ có đúng một instance
    - Cơ chế hoạt động: Giả sử đã tạo một object (đối tượng), sau đó lại tạo ra một object mới. Thay vì nhận về một object mới, sẽ nhận lại chính object đã tạo trước đó. Trong Singleton thì object chính là instance (instance là một đối tượng cụ thể được tại ra từ class và có dữ liệu riêng)
- Cung cấp một global point (điểm truy cập toàn cục) tới instance đó

Singleton dùng khi có đúng 1 bản là yêu cầu bắt buộc hoặc hợp lý và nhiều chỗ trong chương trình cần truy cập bản đó ví dụ điển hình là:
- config/settings - cấu hình đọc 1 lần cả ứng dụng dùng chung
- logger - mọi module ghi log vào 1 chỗ

***1.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
    + Ví dụ một database Connection Manager (thành phần quản lý các kết nối tới database, chịu trách nhiệm mở, cấp và đóng connection cho phần còn lại của ứng dụng) dùng một instance thay vì tạo nhiều connection

    ![Singleton: nhiều client cùng dùng một instance](images/singleton.png)

    + Cách sử dụng unit test
        -Singleton có 2 cam kết cần kiểm tra là tạo nhiều lần chỉ ra một instance và mọi nơi dùng chung một tài nguyên
        -Vì vậy unit test sẽ cần test 2 chức năng này bằng cách tạo ra 2 hàm riêng và khi chạy pytest ra 2 passed là đúng còn failed là Singleton bị lỗi
    + Code Sample
    Ví dụ code với ví dụ bên trên, một database Connection Manager (thành phần quản lý các kết nối tới database, chịu trách nhiệm mở, cấp và đóng connection cho phần còn lại của ứng dụng) dùng một instance thay vì tạo nhiều connection
    ```python
    class ConnectionManager: #Khai báo class
        _instance = None # biến duy nhất, ban đầu đặt None vì chưa tạo gì

        def __new__(cls): #Hàm đảm bảo chỉ có một object connection duy nhất           
            if cls._instance is None: #kiểm tra xem có object chưa
                cls._instance = super().__new__(cls) #Nếu chưa có tạo object thật, cất vào instance
                cls._instance.connection = None #trạng thái chưa có connection
            return cls._instance #trả về object mới tạo hoặc đã có

        #Hàm xin connection
        def get_connection(self):
            if self.connection is None:
                self.connection = "connection tới database"
            return self.connection

        #Hàm đóng connection
        def close(self):
            self.connection = None   

    # Gọi tạo hai lần thì có ra cùng một object không. Đúng thì đạt, nghĩa là class đảm bảo chỉ có một instance.             
    def test_same_instance():
        assert ConnectionManager()is ConnectionManager()

    #xin connection qua hai lần tạo manager thì có ra cùng một connection không. Đúng thì đạt, nghĩa là cả ứng dụng dùng chung một connection thay vì mở nhiều cái.
    def test_share_connection():
        assert ConnectionManager().get_connection() is ConnectionManager().get_connection()    
    ```             
***1.2 Ví dụ thực tế trong framework***

+ Framework Python (FastAPI): Singleton được áp dụng trong dự án ở file [config.py](../ev-charging-platform/backend/app/config.py#L48)

```python
# config.py: tạo instance duy nhất
class Settings(BaseSettings):
    database_url: str = "postgresql://ev:ev@localhost:5432/ev"
    ...

settings = Settings()

# file khác: dùng lại cùng instance
from app.config import settings
```

Python chỉ nạp một module một lần, nên object `settings` tạo ở cuối `config.py` được mọi file `import` dùng chung. Không cần `__new__` hay `_instance`. Django cũng làm tương tự với `django.conf.settings`.

***1.3 Bài tập nâng cao: code và unit test***

Đề bài: Viết class `Logger` dùng làm nơi ghi log chung cho cả ứng dụng, áp dụng Singleton, và đảm bảo hoạt động đúng khi nhiều thread chạy cùng lúc.

Yêu cầu:
    1. `Logger` là Singleton: tạo bao nhiêu lần cũng chỉ có một instance.
    2. Có hàm `log(message)` ghi message vào một danh sách bên trong `Logger`.
    3. Có hàm `get_logs()` trả về danh sách các message đã ghi.
    4. Khi 20 thread cùng tạo `Logger`, tất cả phải nhận cùng một instance.
    5. Khi 20 thread cùng gọi `log(...)`, danh sách phải có đúng 20 message, không mất message nào.

Yêu cầu unit test:
    1. Tạo `Logger` hai lần, hai object là một.
    2. 20 thread cùng tạo `Logger`, chỉ có một instance.
    3. 20 thread cùng ghi log, `get_logs()` có đúng 20 message.
    4. Reset `Logger` trước mỗi test để các test không ảnh hưởng nhau.

+ Gợi ý: `threading.Lock` giúp chỉ một thread được vào đoạn code tạo instance tại một thời điểm.

+ Câu hỏi cuối bài: Nếu bỏ `Lock` đi, chuyện gì có thể xảy ra, và vì sao?

```python
import threading
import pytest

class logger:
    _instance = None #chỗ cất instance duy nhất
    _lock = threading.Lock() #khóa dùng chung cho mọi thread

    #Singleton
    def __new__(cls): 
        with cls._lock: #chỉ cho 1 thread đi vào khối bên dưới tại 1 thời điểm
            if cls._instance is None:
                cls._instance = super().__new__(cls)
                cls._instance._logs = []
        return cls._instance

    def log(self, message): #Ghi 1 dòng log
        with self._lock:
            self._logs.append(message)

    def get_logs(self): #lấy danh sách log
        return list(self._logs)

#Chạy tự động trước mỗi test, mỗi test bắt đầu với logger mới không dính log test trước
@pytest.fixture(autouse=True) 
def reset_logger():
    Logger._instance = None

# Tạo 20 thread, mỗi thread chạy theo target với số thứ tự
def run_in_threads(target, count=20): 
    threads = [threading.Thread(target=target, args=(i,)) for i in range(count)]
    for thread in threads:
        thread.start()
    for thread in threads:
        thread.join()

# Test khẳng định cùng một object
def test_same_instance():
    assert Logger() is Logger()

#20 thread cùng tạo Logger cho vào danh sách instances    
def test_same_instance():
    instance = []
    run_in_threads(lambda i: instances.append(Logger()))
    assert len({id(item) for item in instances})==1

#20 threads cùng ghi logs và khẳng định có đúng 20 dòng
def test_threads_write_all_logs():
    run_in_threads(lambda i: Logger().log(f"message{i}"))
    assert len(Logger().get_logs()) == 20
```python

Bỏ Lock thì hai thread có thể cùng thấy _instance is None trước khi bên kia kịp gán, nên cùng tạo, ra hai instance, và log bị chia vào hai danh sách. Lỗi này chỉ xảy ra khi thời điểm trùng nhau, nên test có thể lúc đạt lúc không. Đây là loại lỗi khó tìm.

**2. Factory Method**
- Factory Method là một design patterns thuộc nhóm cretional (khởi tạo). Nó chung cấp một interface để tạo đối tượng trong superclass, nhưng cho phép các subclass thay đổi kiểu đối tượng sẽ được tạo
- Problem: Tưởng tượng bạn xây dựng 1 ứng dụng quản lý logistic, phiên bản đầu tiên chỉ vận chuyển bằng xe tải, code nằm trong class Truck. Sau một thời gian, ứng dụng trở nên phổ biến và bạn nhận hàng chục yêu cầu từ vận tải đường biển muốn tích hợp logistic đường biển vào ứng dụng. Hiện tại phần lớn code phụ thuộc vào class Truck, thêm Ship vào ứng dụng sẽ buộc bạn phải sửa toàn bộ codebase, sau này khi có phương tiện khác bạn sẽ lại phải sửa lại chỗ đó thêm 1 lần nữa.
- Solution: Factory Method đề xuất thay các lời gọi khởi tạo đối tượng trực tiếp (dùng toán tử new) bằng lời gọi tới một phương thức đặc biệt gọi là Factoty Method tức là các đối tượng vẫn được tạo bằng toán tử new nhưng nó gọi bên trong factory method. Giờ đây có thể ghi đè factory method trong một subclass và thay đổi class của các product mà phương thức đó tạo ra. Tuy nhiên có một hạn chế nhỏ: các subclass chỉ có thể trả về các kiểu product khác nhau nếu những product đó chung một base class hoặc interface. Ví dụ cả Truck và Ship đều phải implement (cài đặt) interface Transport, interface này phải khai báo một phương thức là deliver. Mỗi class cài đặt phương thức này theo cách riêng: xe tải đi đường bộ, tàu giao hàng bằng đường biến. Factory Method trong class RoadLogistic trả về đối tượng xe tải còn factory method trong class SeaLogistic trả về đối tượng tàu thủy. Đoạn code sử dụng Factory Method không thấy sự khác biệt giữa các product thực tế mà các subclass trả về. Client xem tất cả product là Transport trừu tượng. Client biết mọi đối tượng vận chuyển đều có phương thức deliver, còn nó hoạt động cụ thể như nào thì client không quan tâm.

***2.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Factory Method: trung tâm Logistics có hai chi nhánh Road Logistics và Sea Logistics](images/factory_method_logistics.png)

![Factory Method: sơ đồ UML Logistics, RoadLogistics, SeaLogistics và createTransport()](images/factory_method_uml.png)

+ Cách sử dụng unit test 

Factory Method có 3 cam kết:
    - Mỗi subclass trả về đúng loại product: RoadLogistics trả Truck, SeaLogistics trả Ship.
    - Mọi product đều tuân theo interface chung: có phương thức deliver().
    - Client code chạy được với mọi creator mà không cần biết product cụ thể. Đây là lợi ích chính của pattern.
    - Ngoài ra nên có một test cho trường hợp thêm loại mới (ví dụ AirLogistics) mà không phải sửa client code. Test này chứng minh nguyên tắc Open-Closed.

+ Code Sample 

Code Factory Method
```python

#Tạo Product 1: Xe tải
class Truck:
    def deliver(self):
        return "Giao hang duong bo"

#Tạo Product 2: Tàu thủy
class Ship:
    def deliver(self):
        return "Giao hang dương bien"

#Class cha chứa Factory Method
class Logistics:
    def create_transport(self): #Factory Method để subclass tự định nghĩa
        raise NotImplementedError

    def plan_delivery(self): #Dùng product do Factory method tạo
        transport = self.create_transport() #Gọi Factoty Method
        return transport.deliver() #Chỉ cần biết có deliver(), không cần biết là xe hay tàu

#Creator cụ thể: logistics đường bộ
class RoadLogistics(Logistics):
    def create_transport(self): #Ghi đè Factory Method
        return truck() #Tạo xe tải

# Creator cụ thể: logistics đường biển
class SeaLogistics(Logistics):        
    def create_transport(self):
        return Ship() #Tạo tàu thủy
```
Code unit test cho đoạn code trên
```python
from logistics import Truck, Ship, Logistics, RoadLogistics, SeaLogistics

#Test 1: Đường bộ phải tạo ra xe tải
def test_road_creates_truck():
    transport = RoadLogistics().create_transport() #Tạo creator rồi gọi factory method
    assert isinstance(transport, Truck) #Kết quả phải là Truck

#Test 2: Đường biển phải tạo ra tàu
def test_road_creates_ship():
    transport = SeaLogistics().create_transport()
    assert isinstance(transport, Ship)

#Test 3: Client code chạy đúng với đường bộ
def test_plan_delivery_road():
    assert RoadLogistics().plan_delivery()=="Giao hang duong bo" 

#Test 4: Client code chạy đúng với đường thủy
def test_plan_delivery_sea():
    assert SeaLogistics().plan_delivery()=="Giao hang duong bien" 

# Test 5: class cha không tự tạo được product
def test_base_logistics_has_no_product():
    try:
        Logistics().create_transport()
        assert False
    except NotImplementError:
        pass
```

***2.2 Ví dụ thực tế trong framework***
***2.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Hệ thống thông báo (Notification)

Ứng dụng cần gửi thông báo cho người dùng qua nhiều kênh: Email, SMS, Push. Mỗi kênh có cách gửi và cách kiểm tra dữ liệu riêng.

+ Yêu cầu

    - Tạo interface Notification có phương thức send(message).
    - Tạo 3 product: EmailNotification, SmsNotification, PushNotification. Mỗi cái trả về chuỗi riêng, ví dụ "Email: Xin chao".
    - Tạo creator NotificationService có factory method create_notification() và phương thức notify(message) dùng product đó.
    - Tạo 3 creator con: EmailService, SmsService, PushService.
    - Nâng cao 1: SmsNotification phải kiểm tra tin nhắn không quá 160 ký tự, nếu dài hơn thì ném ValueError.
    - Nâng cao 2: thêm kênh Zalo mà không sửa dòng nào trong NotificationService.

+ Unit test cần có

    - Mỗi creator tạo đúng loại product.
    - notify() trả đúng kết quả cho từng kênh.
    - SMS quá 160 ký tự thì ném ValueError (dùng pytest.raises).
    - Thêm kênh Zalo ngay trong test, chạy được mà không sửa code cũ (kiểm tra nguyên tắc Open-Closed).

- Code Factory Method (file notification.py)
```python
class Notification:                          # Interface chung cho mọi kênh thông báo
    def send(self, message):                 # Phương thức mọi kênh đều phải có
        raise NotImplementedError            # Class cha không biết gửi thế nào, subclass phải tự ghi đè


class EmailNotification(Notification):       # Product 1: kênh Email, kế thừa Notification
    def send(self, message):                 # Ghi đè send cho riêng Email
        return "Email: " + message           # Trả chuỗi có tiền tố "Email: "


class SmsNotification(Notification):         # Product 2: kênh SMS
    MAX_LENGTH = 160                         # Hằng số: số ký tự tối đa của một tin SMS

    def send(self, message):
        if len(message) > self.MAX_LENGTH:   # len() đếm ký tự; nếu dài quá giới hạn
            raise ValueError("SMS khong duoc qua 160 ky tu")  # Ném lỗi, không gửi
        return "SMS: " + message             # Hợp lệ thì trả chuỗi có tiền tố "SMS: "


class PushNotification(Notification):        # Product 3: kênh Push
    def send(self, message):
        return "Push: " + message


class NotificationService:                   # Creator: class cha chứa factory method
    def create_notification(self):           # Factory method, để subclass tự định nghĩa
        raise NotImplementedError            # Class cha không biết tạo kênh nào

    def notify(self, message):               # Client code: dùng product do factory method tạo
        notification = self.create_notification()  # Gọi factory method, không viết EmailNotification() ở đây
        return notification.send(message)    # Chỉ cần biết có send(), không cần biết kênh nào


class EmailService(NotificationService):     # Creator cụ thể 1
    def create_notification(self):           # Ghi đè factory method
        return EmailNotification()           # Tạo kênh Email


class SmsService(NotificationService):       # Creator cụ thể 2
    def create_notification(self):
        return SmsNotification()


class PushService(NotificationService):      # Creator cụ thể 3
    def create_notification(self):
        return PushNotification()
```

- Code unit test (file test_notification.py)
```python
import pytest                                # Thư viện test, cần cho pytest.raises
from notification import (                   # Lấy các class cần test từ file notification.py
    Notification, EmailNotification, SmsNotification, PushNotification,
    NotificationService, EmailService, SmsService, PushService,
)


def test_email_service_creates_email():      # Creator Email phải tạo ra EmailNotification
    assert isinstance(EmailService().create_notification(), EmailNotification)


def test_sms_service_creates_sms():          # Creator SMS phải tạo ra SmsNotification
    assert isinstance(SmsService().create_notification(), SmsNotification)


def test_push_service_creates_push():        # Creator Push phải tạo ra PushNotification
    assert isinstance(PushService().create_notification(), PushNotification)


def test_notify_email():                     # notify() trả đúng kết quả cho Email
    assert EmailService().notify("Xin chao") == "Email: Xin chao"


def test_notify_sms():                       # notify() trả đúng kết quả cho SMS
    assert SmsService().notify("Xin chao") == "SMS: Xin chao"


def test_notify_push():                      # notify() trả đúng kết quả cho Push
    assert PushService().notify("Xin chao") == "Push: Xin chao"


def test_sms_over_160_characters_raises_error():   # SMS 161 ký tự phải bị từ chối
    with pytest.raises(ValueError):          # Mong đợi đoạn bên dưới ném ValueError
        SmsService().notify("a" * 161)       # "a" * 161 tạo chuỗi 161 chữ a


def test_sms_exactly_160_characters_is_ok(): # Biên: đúng 160 ký tự vẫn hợp lệ
    assert SmsService().notify("a" * 160) == "SMS: " + "a" * 160


def test_base_service_has_no_product():      # Class cha không tự tạo được product
    with pytest.raises(NotImplementedError):
        NotificationService().create_notification()


def test_add_zalo_without_changing_old_code():     # Kiểm tra nguyên tắc Open-Closed
    class ZaloNotification(Notification):    # Product mới, định nghĩa ngay trong test
        def send(self, message):
            return "Zalo: " + message

    class ZaloService(NotificationService):  # Creator mới
        def create_notification(self):
            return ZaloNotification()

    assert ZaloService().notify("Xin chao") == "Zalo: Xin chao"  # notify() cũ chạy được, không sửa dòng nào
```

**3. Builder**
- Builder là một Cretional pattern (nhóm khởi tạo), cho phép xây các đối tượng phức tạp từng bước một. Pattern này cho phép tạo ra nhiều kiểu và nhiều biểu diễn khác nhau của một đối tượng, nhưng luôn dùng chung một đoạn code khởi tạo. Hãy tưởng tượng một đối tượng phức tạp đòi hỏi phải khởi tạo vất cả, từng bước, rất nhiều field và các đối tượng lồng nhau (nested object). Code khởi tạo như vậy thường bị chôn bên trong một constructor khổng lồ với hàng loạt tham số, tệ hơn thì nó có thể bị rải rác khắp các client code.
- Problem: Hãy nghĩ cách tạo ra đối tượng House. Để xây một ngôi nhà đơn giản, bạn cần dựng bốn bức tường và một cái nền, lắp một cửa ra vào, lắp hai cửa sổ và xây mái nhà. Nhưng nếu bạn muốn một ngôi nhà lớn hơn, sáng hơn, có sân sau và nhiều tiện ích khác (hệ thống sười, hệ thống nước, hệ thống điện) thì sao ? Giải pháp đơn giản nhất là mở rộng class House cơ sở và tạo một tập các subclass để bao phủ mọi tổ hợp tham số. Có một cách khác không cần "đẻ" thêm subclass. Bạn có thể tạo một constructor khổng lồ ngay trong class House cơ sở, chứa mọi tham số có thể có để điều khiển đối tượng nhà. Cách này đúng là loại bỏ được nhu cầu dùng subclass, nhưng lại tạo ra một vấn đề khác. Trong hầu hết trường hợp, phần lớn các tham số sẽ không được dùng, khiến các lời gọi constructor trở nên rất xấu. Ví dụ, chỉ một phần nhỏ các ngôi nhà có hồ bơi, nên các tham số liên quan đến hồ bơi sẽ vô dụng trong chín trên mười lần.
- Solution: Builder Pattern đề xuất tách code xây dựng đối tượng ra khỏi chính class của nó, và chuyển sang các đối tượng riêng gọi là builder. Pattern này tổ chức việc xây dựng đối tượng thành một tập các bước (buildWall, BuilDoor,...). Để tạo một đối tượng, bạn thực thi một chuỗi các bước này trên một đối tượng builder. Điểm quan trọng là bạn không cần gọi tất cả các bước. Bạn chỉ gọi những bước cần thiết để tạo ra một cấu hình (configuration) cụ thể của đối tượng. Một số bước xây dựng có thể cần cách cài đặt khác nhau khi bạn muốn xây nhiều biểu diễn (representation) khác nhau của sản phẩm. Ví dụ, tường của một căn nhà gỗ (cabin) có thể xây bằng gỗ, nhưng tường của lâu đài (castle) phải xây bằng đá. Ví dụ, hãy tưởng tượng một builder xây mọi thứ bằng gỗ và kính, một builder thứ hai xây mọi thứ bằng đá và sắt, và một builder thứ ba dùng vàng và kim cương. Khi gọi cùng một tập các bước, bạn nhận được một ngôi nhà bình thường từ builder đầu, một lâu đài nhỏ từ builder thứ hai và một cung điện từ builder thứ ba. Tuy nhiên, cách này chỉ hoạt động nếu client code gọi các bước xây dựng có thể tương tác với các builder thông qua một interface chung.

***3.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Builder: dây chuyền lắp ráp, sản phẩm được xây qua nhiều bước STEP 1, 2, 3](images/builder_assembly_line.png)

Dây chuyền lắp ráp: sản phẩm được xây qua nhiều bước (STEP 1, 2, 3). Người điều khiển chọn bước nào chạy và chạy theo thứ tự nào, giống Director gọi các bước của Builder để tạo ra đối tượng.

+ Cách sử dụng unit test

Builder có 5 cam kết cần kiểm tra (áp dụng cho mọi bài toán). Dùng 4 tên chung: product (sản phẩm cuối), builder (đối tượng xây), step (bước xây dựng) và director (người quyết định thứ tự gọi các bước).

    - Mỗi bước thêm đúng phần của nó: gọi một step thì product có đúng phần tương ứng, và không có phần nào khác. Ví dụ: gọi add_cheese() thì pizza có phô mai và không có gì thêm.
    - Được bỏ qua bước không cần: product vẫn hợp lệ khi chỉ gọi một số step. Đây là điểm khác biệt chính so với constructor khổng lồ, nơi phải truyền cả tham số không dùng. Ví dụ: pizza cơ bản không có topping nào.
    - Bước tùy chọn hoạt động: gọi thêm step phụ thì phần phụ đó xuất hiện trong product. Ví dụ: gọi thêm add_topping() thì topping có mặt.
    - Cùng quy trình, builder khác thì sản phẩm khác: director gọi cùng một chuỗi step, nhưng mỗi builder cụ thể cài đặt step theo cách riêng nên ra các biểu diễn (representation) khác nhau. Ví dụ: cùng quy trình tạo báo cáo, builder PDF ra file PDF, builder Excel ra file Excel.
    - Sau khi lấy kết quả, builder được reset: lần xây tiếp theo không dính phần của lần trước. Quên reset là lỗi rất hay gặp ở Builder. Ví dụ: lấy pizza thứ nhất xong, pizza thứ hai bắt đầu từ trống, và hai pizza là hai đối tượng khác nhau.

Cách test chung:

    - Không kiểm tra biến nội bộ của builder. Chỉ lấy product cuối qua phương thức trả kết quả (ví dụ get_result() hoặc build()), rồi kiểm tra các thuộc tính của product.
    - Mỗi cam kết viết thành một hàm test riêng, tên hàm nói rõ cam kết đó.
    - Nên thêm một test cho trường hợp lỗi: builder cơ sở chưa cài đặt step thì phải báo lỗi (NotImplementedError), hoặc dữ liệu không hợp lệ thì ném ValueError.

Mẫu khung test dùng lại cho mọi bài toán:

| Cam kết | Cách viết test |
|---|---|
| 1. Mỗi bước thêm đúng phần | Gọi đúng 1 step, lấy product, so sánh với kết quả mong đợi |
| 2. Bỏ qua bước | Chạy quy trình đơn giản, kiểm tra phần tùy chọn không có mặt |
| 3. Bước tùy chọn | Chạy quy trình đầy đủ, kiểm tra phần tùy chọn có mặt |
| 4. Builder khác, kết quả khác | Chạy cùng quy trình với 2 builder, so sánh 2 product |
| 5. Reset | Gọi lấy kết quả 2 lần liên tiếp, kiểm tra lần hai trống và khác đối tượng |

+ Code Sample 

```python
# Code builder
class House:
    def __init__(self):
        self.parts = []

class HouserBuilder:
    def __init__(self):
        self.reset()

    def reset(self):
        self._house = House()

    def build_walls(self):
        raise NotImplementedError

    def build_door(self):
        raise NotImplementedError

    def build_roof(self):
        raise NotImplementedError

    def build_pool(self):
        raise NotImplementedError

    def get_result(self):
        house = self._house
        self.reset()
        return house

class WoodHouseBuilder(HouseBuilder):
    def build_walls(self):
        self._house.parts.append("tuong go")

    def build_door(self):
        self._house.parts.append("cua go")

    def build_roof(self):
        self._house.parts.append("mai ngoi")

    def build_pool(self):
        self._house.parts.append("ho boi nho")

class StoneHouseBuilder(HouseBuilder):        # Builder cụ thể 2: nhà đá
    def build_walls(self):
        self._house.parts.append("tuong da")

    def build_door(self):
        self._house.parts.append("cua sat")

    def build_roof(self):
        self._house.parts.append("mai da")

    def build_pool(self):
        self._house.parts.append("ho boi lon")

class Director:                               # Director: quyết định thứ tự gọi các bước
    def __init__(self, builder):
        self.builder = builder                # Nhận builder bất kỳ, chỉ cần có các bước chung

    def build_simple_house(self):             # Quy trình 1: nhà đơn giản
        self.builder.build_walls()
        self.builder.build_door()
        self.builder.build_roof()
        return self.builder.get_result()      # Không gọi build_pool: bỏ qua bước không cần

    def build_house_with_pool(self):          # Quy trình 2: nhà có hồ bơi
        self.builder.build_walls()
        self.builder.build_door()
        self.builder.build_roof()
        self.builder.build_pool()             # Thêm một bước nữa
        return self.builder.get_result()
```
```python
# Code Unit test
import pytest                                 # Cần cho pytest.raises
from house_builder import HouseBuilder, WoodHouseBuilder, StoneHouseBuilder, Director

def test_each_step_adds_its_part():           # Cam kết 1: mỗi bước thêm đúng phần
    builder = WoodHouseBuilder()
    builder.build_walls()                     # Chỉ gọi đúng một bước
    house = builder.get_result()
    assert house.parts == ["tuong go"]        # Nhà chỉ có đúng tường gỗ

def test_can_skip_steps():                    # Cam kết 2: bỏ qua bước không cần
    house = Director(WoodHouseBuilder()).build_simple_house()
    assert "ho boi nho" not in house.parts    # Không có hồ bơi
    assert len(house.parts) == 3              # Chỉ có tường, cửa, mái

def test_optional_step_adds_pool():           # Cam kết 3: bước tùy chọn hoạt động
    house = Director(WoodHouseBuilder()).build_house_with_pool()
    assert "ho boi nho" in house.parts        # Có hồ bơi

def test_same_steps_different_builders_give_different_houses():   # Cam kết 4
    wood = Director(WoodHouseBuilder()).build_simple_house()      # Cùng quy trình, builder gỗ
    stone = Director(StoneHouseBuilder()).build_simple_house()    # Cùng quy trình, builder đá
    assert wood.parts == ["tuong go", "cua go", "mai ngoi"]
    assert stone.parts == ["tuong da", "cua sat", "mai da"]

def test_get_result_resets_builder():         # Cam kết 5: reset sau khi lấy kết quả
    builder = WoodHouseBuilder()
    builder.build_walls()
    first = builder.get_result()              # Lấy nhà thứ nhất
    second = builder.get_result()             # Lấy tiếp mà không xây gì thêm
    assert first.parts == ["tuong go"]        # Nhà thứ nhất vẫn nguyên
    assert second.parts == []                 # Nhà thứ hai trống, không dính phần cũ
    assert first is not second                # Hai ngôi nhà là hai đối tượng khác nhau

def test_base_builder_has_no_steps():         # Builder cơ sở không tự xây được
    with pytest.raises(NotImplementedError):
        HouseBuilder().build_walls()
```

***3.2 Ví dụ thực tế trong framework***
***3.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Tạo báo cáo (Report Builder)

Ứng dụng cần xuất báo cáo ở nhiều định dạng: văn bản thuần (text) và HTML. Mỗi báo cáo gồm tiêu đề, phần mở đầu, các dòng dữ liệu và chân trang. Không phải báo cáo nào cũng cần đủ các phần.

+ Yêu cầu

    - Tạo product Report có danh sách các phần (parts) và phương thức render() trả về toàn bộ nội dung báo cáo thành một chuỗi.
    - Tạo builder cơ sở ReportBuilder với các bước: set_title(title), add_intro(text), add_row(text), add_footer(text), và get_result() để lấy báo cáo.
    - Tạo 2 builder cụ thể: TextReportBuilder (ví dụ "TITLE: Bao cao") và HtmlReportBuilder (ví dụ "<h1>Bao cao</h1>").
    - Tạo Director có 2 quy trình: build_simple_report() chỉ có tiêu đề và các dòng dữ liệu, build_full_report() có đủ tiêu đề, phần mở đầu, dòng dữ liệu và chân trang.
    - Nâng cao 1: báo cáo bắt buộc phải có tiêu đề. Nếu gọi get_result() mà chưa gọi set_title() thì ném ValueError.
    - Nâng cao 2: add_row() cho phép gọi nhiều lần để thêm nhiều dòng dữ liệu, và kết quả phải giữ đúng thứ tự đã thêm.
    - Nâng cao 3: các step trả về chính builder (method chaining) để viết được builder.set_title("A").add_row("B").
    - Nâng cao 4: sau get_result(), builder phải được reset, lần xây tiếp theo không dính tiêu đề hay dòng dữ liệu của báo cáo trước.

+ Unit test cần có

    - Mỗi step thêm đúng phần của nó vào báo cáo.
    - Quy trình đơn giản không có phần mở đầu và chân trang.
    - Quy trình đầy đủ có đủ các phần, đúng thứ tự.
    - Cùng quy trình, TextReportBuilder và HtmlReportBuilder cho ra hai kết quả khác nhau.
    - Gọi get_result() khi chưa có tiêu đề thì ném ValueError (dùng pytest.raises).
    - Thêm nhiều dòng dữ liệu thì giữ đúng thứ tự.
    - Method chaining hoạt động: mỗi step trả về chính builder đó.
    - Sau get_result(), báo cáo kế tiếp không dính dữ liệu của báo cáo trước.

```python
# Code Builder
class Report:
    def __init__(self, parts):
        self.parts = parts

    def render(self):
        return "\n".join(self.parts)

class ReportBuilder:
    def __init__(self):
        self.reset()

    def reset(self):
        self._title = None
        self._parts = []

    def set_title(self, title):
        self._title = self._format_title(title)    # Định dạng tiêu đề theo kiểu của builder con
        return self                           # Trả về chính builder để gọi nối tiếp (method chaining)

    def add_intro(self, text):
        self._parts.append(self._format_intro(text))   # Thêm phần mở đầu vào cuối danh sách
        return self

    def add_row(self, text):
        self._parts.append(self._format_row(text))     # Thêm một dòng dữ liệu, giữ đúng thứ tự thêm
        return self

    def add_footer(self, text):
        self._parts.append(self._format_footer(text))  # Thêm chân trang
        return self

    def get_result(self):                     # Lấy báo cáo hoàn chỉnh
        if self._title is None:               # Chưa gọi set_title()
            raise ValueError("Bao cao bat buoc phai co tieu de")   # Ném lỗi, không tạo báo cáo
        report = Report([self._title] + self._parts)  # Tiêu đề luôn đứng đầu, rồi tới các phần
        self.reset()                          # Reset để lần xây sau không bị dính dữ liệu cũ
        return report

    def _format_title(self, text):            # Các hàm định dạng: class cha chưa biết kiểu nào
        raise NotImplementedError             # Builder con bắt buộc phải ghi đè

    def _format_intro(self, text):
        raise NotImplementedError

    def _format_row(self, text):
        raise NotImplementedError

    def _format_footer(self, text):
        raise NotImplementedError

class TextReportBuilder(ReportBuilder):       # Builder cụ thể 1: báo cáo văn bản thuần
    def _format_title(self, text):
        return "TITLE: " + text

    def _format_intro(self, text):
        return "INTRO: " + text

    def _format_row(self, text):
        return "- " + text

    def _format_footer(self, text):
        return "FOOTER: " + text

class HtmlReportBuilder(ReportBuilder):       # Builder cụ thể 2: báo cáo HTML
    def _format_title(self, text):
        return "<h1>" + text + "</h1>"

    def _format_intro(self, text):
        return "<p>" + text + "</p>"

    def _format_row(self, text):
        return "<li>" + text + "</li>"

    def _format_footer(self, text):
        return "<footer>" + text + "</footer>"

class Director:                               # Director: quyết định thứ tự gọi các bước
    def __init__(self, builder):
        self.builder = builder                # Nhận builder bất kỳ (Text hoặc Html)

    def build_simple_report(self):            # Quy trình 1: chỉ tiêu đề và dòng dữ liệu
        self.builder.set_title("Bao cao")
        self.builder.add_row("Dong 1")
        self.builder.add_row("Dong 2")
        return self.builder.get_result()      # Bỏ qua intro và footer

    def build_full_report(self):              # Quy trình 2: đủ mọi phần
        self.builder.set_title("Bao cao")
        self.builder.add_intro("Mo dau")
        self.builder.add_row("Dong 1")
        self.builder.add_row("Dong 2")
        self.builder.add_footer("Het")
        return self.builder.get_result()

```

**II. Structural Patterns (nhóm cấu trúc)**
4. Adapter

- Adapter là một structural design patterns cho phép các đối tượng không có interface không tương thích với nhau cùng cộng tác (collaborate). Hiểu đơn giản giống như một ổ chuyển đổi phích cắm, nó đứng giữa để thiết bị có chân cắm kiểu này dùng được với ổ điện kiểu kia, mà không phải sửa thiết bị hay ổ điện.
- Problem: Hãy tưởng tượng bạn đang xây dựn một ứng dụng theo dõi thị trường chứng khoán. Ứng dụng tải dữ liệu cổ phiếu từ nhiều nguồn ở định dạng XML rồi hiển thị các biểu đồ và sơ đồ đẹp mắt cho người dùng. Đến một lúc nào đó bạn quyết định cải tiến ứng dụng bằng cách thêm một thư viện phân tích thông minh của bên thứ 3, nhưng có 1 vướng mắc: thư viện phân tích chỉ làm việc với dữ liệu ở định dạng JSON. Bạn có thể sửa thư viện để nó làm việc với XML nhưng việc này có thể làm hỏng một số đoạn code hiện có phụ thuộc vào thư viện. Tệ hơn nữa, ngay từ đầu bạn không có quyền truy cập vào mã nguồn của thư viện, tức cách này không thực hiện được. Lúc này Adapter giải quyết vấn đề: thay vì sửa thư viện, tạo một lớp trung gian chuyển XML thành JSON
- Solution: Bạn có thể tạo một adapter, chuyển đổi interface của một đối tượng sao cho đối tượng khác có thể hiểu được. Adapter bao bọc (wrap) một trong các đối tượng để che giấu sự phức tạp của việc chuyển đổi đang diễn ra ngầm phía sau. Đối tượng bị bao bọc thậm chí không biết đến sự tồn tại của adapter. Ví dụ bạn có thể bao bọc một đối tượng làm việc với đơn vị m và km bằng một adapter chuyển toàn bộ dữ liệu sang đơn vị Anh như feet và dặm. Adapter không chỉ chuyển đổi dữ liệu sang nhiều định dạng khác nhau mà còn giúp các đối tượng có interface khác nhau cộng tác với nhau, cách hoạt động như sau:
    ~ Adapter nhận một interface tương thích với một trong các đối tượng hiện có.
    ~ Thông quan interface này đối tượng hiện có thể gọi các phương thức của adapter một cách an toàn. Khi nhận được lời gọi, Adapter chuyển yêu cầu sang đối tượng thứ hai, nhưng theo định dạng và thứ tự mà đối tượng thứ 2 mong đợi.
    ~ Đôi khi còn có thể tạo ra Adapter hai chiều (two-way adapter) chuyển đổi theo cả 2 hướng
Quay lại ứng dụng chứng khoán, để giải quyết tình thế khó xử về định dạng không tương thích, bạn có thể tạo ra các adapter XML sang JSON cho mọi class của thư viện phân tích mà code của bạn làm việc trực tiếp. Sau đó banjchinhr code để chỉ giao tieeos cới thư viện thông qua các adapter này. Khi một adapter nhận lời gọi, nó dịch dữ liệu XML đến thành cấu trúc JSON, rồi chuyển lời gọi tới các phương thức thích hợp của đối tượng phân tích được giao.

***4.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Adapter: bộ chuyển đổi cho phép ô tô chạy trên đường ray](images/adapter_car_to_rail.png)

Bộ chuyển ô tô sang đường ray (Car-to-Rail Adapter): ô tô không chạy được trên đường ray, nên người ta đặt nó lên một bộ chuyển đổi có bánh tàu hỏa. Cả ô tô lẫn đường ray đều không phải sửa, giống Adapter cho phép hai interface không tương thích làm việc với nhau.

![Adapter: ứng dụng có dữ liệu XML không dùng được thư viện phân tích chỉ nhận JSON](images/adapter_xml_json.png)

Vấn đề trong ứng dụng chứng khoán: nhà cung cấp dữ liệu trả về XML, còn thư viện phân tích chỉ nhận JSON, nên ứng dụng không thể đưa dữ liệu thẳng vào thư viện. Adapter đứng ở giữa để chuyển XML thành JSON.

+ Cách sử dụng unit test

Adapter có 5 cam kết cần kiểm tra (áp dụng cho mọi bài toán). Dùng 3 tên chung: client (bên gọi), adapter (bộ chuyển đổi) và adaptee (đối tượng bị bao bọc, thường là thư viện bên thứ ba).

    - Chuyển đổi dữ liệu đúng: thứ adaptee nhận được phải đúng định dạng nó mong đợi. Ví dụ: XML đưa vào thì adaptee nhận được JSON có đúng cấu trúc.
    - Chuyển lời gọi đúng: adapter gọi adaptee đúng phương thức và đúng số lần (thường 1 lần).
    - Trả kết quả về đúng cho client: kết quả của adaptee đi qua adapter, không bị mất hay đổi sai.
    - Dữ liệu sai thì báo lỗi rõ ràng: adapter ném lỗi và không gọi adaptee với dữ liệu hỏng.
    - Chạy được với adaptee thật: ngoài test bằng giả lập, có một test chạy với đối tượng thật để chắc phần chuyển đổi khớp.

Kỹ thuật chính: dùng đối tượng giả (fake) thay adaptee.

    - Adaptee thường là thư viện bên ngoài, khó kiểm soát.
    - Trong test, bạn tạo một lớp giả FakeAnalytics có cùng phương thức, nhưng chỉ ghi lại những gì nó nhận được.
    - Nhờ đó bạn kiểm tra chính xác adapter đã đưa gì cho adaptee, mà không phụ thuộc vào thư viện thật.

+ Code Sample 

```python
# Code sample Adapter
import json
import xml.etree.ElementTree as ET # Thư viện đọc XML

class StockAnalytics:
    def analyze(self, json_data):
        stocks = json.load(json_data)
        highest = max(stocks, key=lambda stock: stock ["price"]) #Tìm cổ phiếu có giá cao nhất
        return "Co phieu co gia cao nhat:" + highest["symbol"]

class XmlToJsonAdapter:
    def __init__(self, analytics): # Nhận Adapter từ bên ngoài
        self._analytics = analytics # Giữ tham chiếu đến Adapter

    def analyze(self, xml_data):
        json_data = self._to_json(xml_data)
        return self._analytics.analyze(json_data)

    def _to_json(self, xml_data):
        try:
            root = Et.fromstring(xml_data)
        except ET.ParseError as error:
            raise ValueError("XML khong hop le") from error 

        stock = []
        for node in root.findall("stock"):
            symbol = node.findtext("symbol")
            price = node.findtext("price")
            if symbol is None or price is None:
                raise ValueError("Thieu symbol hoac price")
            stocks.append({"symbol":symbol, "price":float(price)})

        if not stocks:
            raise ValueError("khong co co phieu nao")
        return json.dumps(stocks)
```

```python
# Code unit test

import json # Để đọc lại JSON mà fake nhận được
import pytest # Công cụ chạy test
from stock_adapter import StockAnalytics, XmlToJsonAdapter # Lấy các class cần test

XML = """
<stocks>
    <stock><symbol>FPT</symbol><price>120.5</price></stock>
    <stock><symbol>VNM</symbol><price>70</price></stock>
</stocks>
"""  # Dữ liệu mẫu dùng chung (số liệu giả định)

class FakeAnalytics:
    def __init__(self):
        self.received = []

    def analyze(self,json_data):
        self.received.append(json_data)
        return "ket qua gia"

def test_coverts_xml_to_expected_json(): # Cam kết 1: chuyển đổi đúng
    fake = FakeAnalytics()
    XmlToJsonAdapter(fake).analyze(XML)
    assert json.load(fake.received[0]) == [
        {"symbol": "FPT", "price": 120.5},
        {"symbol": "VNM", "price": 70.0},
    ]

def test_calls_adaptee_exactly_once():
    fake = FakeAnalytics()
    XmlToJsonAdapter(fake).analyze(XML)
    assert len(fake.received) == 1

def test_returns_adaptee_result_to_client():  # Cam kết 3: trả kết quả về đúng
    result = XmlToJsonAdapter(FakeAnalytics()).analyze(XML)
    assert result == "ket qua gia"

@pytest.mark.parametrize("bad_xml", [         # Chạy cùng một test với 4 dữ liệu sai
    "khong phai xml",                         # Sai cú pháp
    "<stocks></stocks>",                      # Rỗng
    "<stocks><stock><symbol>FPT</symbol></stock></stocks>",   # Thiếu giá
    "<stocks><stock><symbol>FPT</symbol><price>abc</price></stock></stocks>",  # Giá không phải số
])
def test_rejects_bad_data_without_calling_adaptee(bad_xml):   # Cam kết 4
    fake = FakeAnalytics()
    with pytest.raises(ValueError):           # Phải ném ValueError
        XmlToJsonAdapter(fake).analyze(bad_xml)
    assert fake.received == []                # Adaptee không được gọi

def test_works_with_real_adaptee():           # Cam kết 5: chạy với adaptee thật
    result = XmlToJsonAdapter(StockAnalytics()).analyze(XML)
    assert result == "Co phieu gia cao nhat: FPT"
```
***4.2 Ví dụ thực tế trong framework***
***4.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Tích hợp cổng thanh toán (Payment Gateway Adapter)

Ứng dụng bán hàng cần thanh toán qua hai cổng của bên thứ ba là AlphaPay và BetaPay (tên giả định). Mỗi cổng có interface riêng và không được sửa. Client chỉ được làm việc với một interface chung.

| | AlphaPay | BetaPay |
|---|---|---|
| Phương thức | make_payment(reference, amount) | charge(cents, note) |
| Đơn vị tiền | VND | cent (USD) |
| Kết quả trả về | dict gồm status và txn, status "OK" là thành công | tuple (code, transaction_id), code 0 là thành công |

+ Yêu cầu

    - Tạo interface chung PaymentProcessor có phương thức pay(order_id, amount_vnd), trả về PaymentResult gồm success và transaction_id.
    - Tạo 2 adapter: AlphaPayAdapter và BetaPayAdapter.
    - Nâng cao 1: BetaPayAdapter đổi số tiền từ VND sang cent, tỷ giá được truyền từ ngoài vào.
    - Nâng cao 2: số tiền nhỏ hơn hoặc bằng 0 thì ném ValueError và không gọi cổng thanh toán.
    - Nâng cao 3: ConnectionError từ cổng thanh toán được chuyển thành lỗi chung PaymentError của ứng dụng.
    - Nâng cao 4: hàm checkout(processor, order_id, amount_vnd) chạy được với cả hai adapter mà không cần if để phân biệt.

+ Unit test cần có

    - Adapter gọi adaptee đúng tham số và đúng 1 lần.
    - Đổi tiền đúng: 50.000 VND với tỷ giá 25.000 VND/USD là 200 cent.
    - Cổng báo thất bại thì success là False.
    - Số tiền không hợp lệ thì ném ValueError và cổng không bị gọi.
    - Lỗi kết nối được chuyển thành PaymentError.
    - Cùng một client chạy được với cả hai cổng.

```python
# Code (payment_adapter.py)
class PaymentError(Exception):
    pass

class PaymentResult:
    def __init__(self, sucess, transaction_id):
        self.sucess = sucess
        self.transaction_id = transaction_id

class AlphaPay:
    def make_payment(self, cents, note):
        return (0, "B-" + note)

class PaymentProcessor:
    def pay(self, order_id, amount_vnd):
        if amount_vnd <= 0:
            raise ValueError ("So tien phai lon hon 0")
        try:
            return self._send(order_id, amount_vnd)
        except ConnectionError as error:
            raise PaymentError("Khong ket noi duoc cong thanh toan") from error
    
    def _send(self, order_id, amount_vnd):
        raise NotImplementError

class AlphaPayAdapter(PaymentProcessor):
    def __init__(self, gateway):
        self._gateway = gateway

    def _send(send, order_id, amount_vnd):
        response = self._gateway.make_payment(order_id, amount_vnd)
        return PaymentResult(response["status"] == "OK", response.get("txn"))

class BetaPayAdapter(PaymentProcessor):
    def __init__(self, gateway, vnd_per_usd):
        self._gateway = gateway
        self._vnd_per_usd = vnd_per_usd

    def _send(self, order_id, amount_vnd):
        result = processor.pay(order_id, amount_vnd)
        if result.sucess:
            return "Thanh toan thanh cong:" + result.transaction_id
        return "Thanh toan that bai"
```

```python
# Code Unit Test
import pytest
from payment_adapter import (AlphaPay, BetaPay, AlphaPayAdapter, BetaPayAdapter,
                             PaymentError, checkout)
class FakeAlphaPay:                            # Cổng giả, ghi lại lời gọi
    def __init__(self, status="OK", error=None):
        self.status = status                   # Trạng thái muốn giả lập
        self.error = error                     # Lỗi muốn giả lập
        self.calls = []                        # Danh sách lời gọi đã nhận

    def make_payment(self, reference, amount):
        self.calls.append((reference, amount))
        if self.error:
            raise self.error
        return {"status": self.status, "txn": "T1"}

class FakeBetaPay:
    def __init__(self, code=0):
        self.code = code
        self.calls = []

    def charge(self, cents, note):
        self.calls.append((cents, note))
        return (self.code, "T2")

def test_alpha_receives_correct_arguments_once():     # Đúng tham số, đúng 1 lần
    fake = FakeAlphaPay()
    AlphaPayAdapter(fake).pay("DH01", 50000)
    assert fake.calls == [("DH01", 50000)]

def test_beta_converts_vnd_to_usd_cents():            # Đổi tiền đúng
    fake = FakeBetaPay()
    BetaPayAdapter(fake, vnd_per_usd=25000).pay("DH01", 50000)
    assert fake.calls == [(200, "DH01")]

@pytest.mark.parametrize("adapter", [                 # Cả hai cổng báo thất bại
    AlphaPayAdapter(FakeAlphaPay(status="FAILED")),
    BetaPayAdapter(FakeBetaPay(code=1), vnd_per_usd=25000),
])
def test_failed_response_becomes_unsuccessful_result(adapter):
    assert adapter.pay("DH01", 50000).success is False

@pytest.mark.parametrize("amount", [0, -1])           # Số tiền không hợp lệ
def test_invalid_amount_does_not_call_adaptee(amount):
    fake = FakeAlphaPay()
    with pytest.raises(ValueError):
        AlphaPayAdapter(fake).pay("DH01", amount)
    assert fake.calls == []                           # Cổng không bị gọi

def test_connection_error_is_translated():            # Đổi lỗi đúng
    fake = FakeAlphaPay(error=ConnectionError())
    with pytest.raises(PaymentError):
        AlphaPayAdapter(fake).pay("DH01", 50000)

@pytest.mark.parametrize("adapter, expected", [       # Một client, hai cổng
    (AlphaPayAdapter(AlphaPay()), "Thanh toan thanh cong: A-DH01"),
    (BetaPayAdapter(BetaPay(), vnd_per_usd=25000), "Thanh toan thanh cong: B-DH01"),
])
def test_same_client_works_with_both_gateways(adapter, expected):
    assert checkout(adapter, "DH01", 50000) == expected
```

5. Decorator

- Khái niệm: Decorator (còn gọi là Wrapper, lớp bọc) là một structural design pattern cho phép gắn thêm hành vi mới vào đối tượng bằng cách đặt đối tượng đó vào bên trong các đối tượng bọc (wrapper) có chứa những hành vi ấy, không cần sửa class gốc.
- Problem: Bạn đang xây dựng một thư viện thông báo. Phiên bản đầu chỉ có class Notifier với phương thức send() gửi email. Sau đó người dùng muốn nhận thêm thông báo qua SMS, Facebook và Slack. Cách đầu tiên là tạo mỗi loại thông báo thành một subclass của Notifier. Nhưng người dùng lại muốn dùng nhiều kênh cùng lúc (ví dụ nhà cháy thì phải báo qua mọi kênh). Nếu tạo subclass cho từng cách kết hợp (SMS + Facebook, SMS + Slack, ...) thì số lượng subclass bùng nổ (combinatorial explosion), làm code của cả thư viện lẫn client phình to.
    ~ Kế thừa (inheritance) mang tính tĩnh: không thể thay đổi hành vi của một đối tượng đang tồn tại lúc runtime, chỉ có thể thay bằng đối tượng của subclass khác.
    ~ Trong đa số ngôn ngữ, một subclass chỉ có một class cha nên không thể kế thừa hành vi của nhiều class cùng lúc.
- Solution: Thay kế thừa bằng kết tập (aggregation) hoặc hợp thành (composition): một đối tượng giữ tham chiếu đến đối tượng khác và ủy quyền (delegate) công việc cho nó. Wrapper có cùng interface với đối tượng được bọc, nên client không phân biệt được hai bên. Wrapper chuyển lời gọi đến đối tượng bên trong và có thể xử lý thêm trước hoặc sau lời gọi đó.
    ~ Giữ hành vi gửi email trong class cơ sở Notifier, còn SMS, Facebook, Slack chuyển thành các decorator.
    ~ Trường tham chiếu của decorator nhận bất kỳ đối tượng nào theo interface chung, nên có thể bọc nhiều lớp chồng lên nhau và cộng dồn hành vi.
    ~ Client bọc đối tượng notifier cơ bản bằng các decorator mình cần, tạo thành cấu trúc dạng ngăn xếp (stack). Client làm việc với decorator ngoài cùng.

***5.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Decorator: búp bê Matryoshka lồng nhau, mỗi lớp bọc lấy lớp bên trong](images/decorator_matryoshka.png)

Búp bê Matryoshka: mỗi con búp bê bọc lấy con bên trong, có thể lồng thêm bao nhiêu lớp tùy ý. Decorator cũng vậy: mỗi wrapper bọc một đối tượng và thêm một phần hành vi của riêng nó.

![Decorator: số subclass bùng nổ khi kết hợp nhiều kênh thông báo](images/decorator_subclass_explosion.png)

Vấn đề khi dùng kế thừa: mỗi cách kết hợp SMS, Facebook, Slack cần một subclass riêng. Chỉ 3 kênh đã có 7 subclass, thêm kênh mới thì số lượng tăng rất nhanh.

![Decorator: so sánh inheritance và aggregation](images/decorator_inheritance_vs_aggregation.png)

Hướng giải quyết: thay kế thừa (class con nhận hành vi từ class cha) bằng kết tập (đối tượng giữ tham chiếu đến đối tượng khác và giao việc cho nó). Decorator dựa trên cách thứ hai.

+ Cách sử dụng unit test

Decorator có 5 cam kết cần kiểm tra (áp dụng cho mọi bài toán). Dùng 3 tên chung: component (interface chung, ví dụ Notifier), concrete component (đối tượng gốc, ví dụ EmailNotifier) và decorator (lớp bọc, ví dụ SmsDecorator).

    - Giữ hành vi gốc: bọc xong, đối tượng bên trong vẫn được gọi. Ví dụ: bọc thêm SMS thì email vẫn được gửi.
    - Thêm đúng hành vi mới: mỗi decorator thêm đúng phần của nó. Ví dụ: SmsDecorator chỉ gửi thêm SMS.
    - Chồng nhiều lớp được: bọc SMS rồi Slack thì cả ba kênh đều gửi, mỗi kênh đúng 1 lần.
    - Đúng thứ tự: decorator xử lý trước hoặc sau lời gọi bên trong đúng như thiết kế.
    - Cùng interface: client dùng đối tượng đã bọc giống hệt đối tượng gốc.

Kỹ thuật chính: không gửi email hay SMS thật, dùng một danh sách ghi nhận (sent).

    - Mỗi lần "gửi", đối tượng chỉ ghi tên kênh và nội dung vào danh sách sent.
    - Test so sánh cả danh sách sent với kết quả mong đợi.
    - Một phép so sánh kiểm tra được cùng lúc kênh nào đã gửi, gửi mấy lần và theo thứ tự nào.

| Cam kết | Cách viết test |
|---|---|
| 1. Giữ hành vi gốc | Bọc 1 lớp, kiểm tra email vẫn có trong sent |
| 2. Thêm đúng hành vi | Bọc 1 lớp, kiểm tra sent chỉ thêm đúng kênh đó |
| 3. Chồng nhiều lớp | Bọc 2 lớp, kiểm tra sent có đủ 3 kênh, không lặp |
| 4. Đúng thứ tự | Đổi thứ tự bọc, kiểm tra thứ tự trong sent đổi theo |
| 5. Cùng interface | Truyền đối tượng gốc và đối tượng đã bọc vào cùng một hàm client |

+ Code Sample 

```python
# Code Decorator (notifier.py)
class Notifier:                                # Component: interface chung
    def send(self, message):
        raise NotImplementedError              # Class con bắt buộc ghi đè

class EmailNotifier(Notifier):                 # Đối tượng gốc: chỉ gửi email
    def __init__(self, sent):
        self._sent = sent                      # Danh sách ghi nhận, thay cho việc gửi thật

    def send(self, message):
        self._sent.append("email: " + message) # "Gửi" email bằng cách ghi vào danh sách

class NotifierDecorator(Notifier):             # Lớp bọc cơ sở, cùng interface với Notifier
    def __init__(self, wrapped, sent):
        self._wrapped = wrapped                # Đối tượng được bọc (gốc hoặc một decorator khác)
        self._sent = sent

    def send(self, message):
        self._wrapped.send(message)            # Chuyển lời gọi vào đối tượng bên trong

class SmsDecorator(NotifierDecorator):         # Thêm kênh SMS
    def send(self, message):
        super().send(message)                  # Cho lớp bên trong gửi trước
        self._sent.append("sms: " + message)   # Rồi thêm phần của mình

class FacebookDecorator(NotifierDecorator):    # Thêm kênh Facebook
    def send(self, message):
        super().send(message)
        self._sent.append("facebook: " + message)

class SlackDecorator(NotifierDecorator):       # Thêm kênh Slack
    def send(self, message):
        super().send(message)
        self._sent.append("slack: " + message)

def alert_fire(notifier):                      # Client: nhận bất kỳ Notifier nào
    notifier.send("chay nha")                  # Không cần biết đã bọc mấy lớp
```
```python
# Code Unit test (test_notifier.py)
import pytest                                  # Công cụ chạy test
from notifier import (Notifier, EmailNotifier, SmsDecorator, FacebookDecorator,
                      SlackDecorator, alert_fire)

def test_wrapping_keeps_original_behavior():   # Cam kết 1: giữ hành vi gốc
    sent = []
    SmsDecorator(EmailNotifier(sent), sent).send("hi")
    assert "email: hi" in sent                 # Email vẫn được gửi

@pytest.mark.parametrize("decorator, channel", [   # Chạy test cho cả 3 decorator
    (SmsDecorator, "sms"),
    (FacebookDecorator, "facebook"),
    (SlackDecorator, "slack"),
])
def test_each_decorator_adds_only_its_channel(decorator, channel):   # Cam kết 2
    sent = []
    decorator(EmailNotifier(sent), sent).send("hi")
    assert sent == ["email: hi", channel + ": hi"]   # Chỉ thêm đúng một kênh

def test_stacked_decorators_send_all_channels():     # Cam kết 3: chồng nhiều lớp
    sent = []
    notifier = SlackDecorator(SmsDecorator(EmailNotifier(sent), sent), sent)
    notifier.send("hi")
    assert sent == ["email: hi", "sms: hi", "slack: hi"]

def test_wrapping_order_changes_sending_order():     # Cam kết 4: đúng thứ tự
    sent = []
    notifier = SmsDecorator(SlackDecorator(EmailNotifier(sent), sent), sent)  # Đổi thứ tự bọc
    notifier.send("hi")
    assert sent == ["email: hi", "slack: hi", "sms: hi"]

def test_client_uses_plain_and_wrapped_the_same_way():   # Cam kết 5: cùng interface
    plain_sent, wrapped_sent = [], []
    alert_fire(EmailNotifier(plain_sent))                # Đối tượng gốc
    alert_fire(SmsDecorator(EmailNotifier(wrapped_sent), wrapped_sent))  # Đối tượng đã bọc
    assert plain_sent == ["email: chay nha"]
    assert wrapped_sent == ["email: chay nha", "sms: chay nha"]

def test_base_notifier_cannot_send():                # Trường hợp lỗi
    with pytest.raises(NotImplementedError):
        Notifier().send("hi")
```

***5.2 Ví dụ thực tế trong framework***
***5.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Lưu trữ báo cáo có nén và mã hóa

Ứng dụng cần lưu báo cáo vào một nguồn dữ liệu. Tùy khách hàng, dữ liệu có thể cần nén, mã hóa, ghi log, hoặc kết hợp nhiều tính năng. Không được sửa class lưu trữ gốc và không tạo subclass cho từng cách kết hợp.

+ Yêu cầu

    - Tạo interface chung DataSource có phương thức write(data) và read(), dữ liệu ở dạng bytes.
    - Tạo đối tượng gốc MemoryDataSource lưu dữ liệu trong bộ nhớ.
    - Tạo 3 decorator: CompressionDecorator (nén), EncryptionDecorator (mã hóa) và LoggingDecorator (ghi log).
    - Tạo 2 hàm client: save_report(source, text) và load_report(source), không cần biết source đã được bọc những lớp nào.
    - Nâng cao 1: đọc ra phải đúng dữ liệu đã ghi, với mọi cách bọc.
    - Nâng cao 2: khóa mã hóa rỗng thì ném ValueError.
    - Nâng cao 3: dữ liệu nén bị hỏng thì ném CorruptedDataError.
    - Nâng cao 4: đọc khi chưa ghi thì ném LookupError, không trả về None.
    - Lưu ý: phần mã hóa chỉ cần cách đơn giản như XOR để minh họa Decorator, không an toàn để dùng trong dự án thật.

+ Unit test cần có

    - Ghi rồi đọc lại ra đúng dữ liệu, với nhiều cách bọc khác nhau.
    - Nén làm dữ liệu được lưu nhỏ hơn dữ liệu gốc.
    - Mã hóa thì dữ liệu được lưu khác văn bản gốc.
    - Đổi thứ tự bọc LoggingDecorator và CompressionDecorator thì kích thước ghi trong log thay đổi.
    - Khóa rỗng, dữ liệu hỏng, đọc khi chưa ghi đều ném đúng exception.

```python
# Code Decorator (data_source.py)
import zlib                                    # Thư viện nén có sẵn của Python

class CorruptedDataError(Exception):           # Lỗi riêng khi dữ liệu nén bị hỏng
    pass

class DataSource:                              # Component: interface chung
    def write(self, data):
        raise NotImplementedError              # Class con bắt buộc ghi đè

    def read(self):
        raise NotImplementedError

class MemoryDataSource(DataSource):            # Đối tượng gốc: lưu trong bộ nhớ
    def __init__(self):
        self.stored = None                     # Chưa có dữ liệu

    def write(self, data):
        self.stored = data                     # Lưu dữ liệu dạng bytes

    def read(self):
        if self.stored is None:                # Chưa từng ghi
            raise LookupError("Chua co du lieu")
        return self.stored

class DataSourceDecorator(DataSource):         # Lớp bọc cơ sở
    def __init__(self, wrapped):
        self._wrapped = wrapped                # Giữ tham chiếu đến đối tượng được bọc

    def write(self, data):
        self._wrapped.write(data)              # Chuyển tiếp lời gọi ghi

    def read(self):
        return self._wrapped.read()            # Chuyển tiếp lời gọi đọc

class CompressionDecorator(DataSourceDecorator):   # Thêm tính năng nén
    def write(self, data):
        super().write(zlib.compress(data))     # Nén rồi mới ghi

    def read(self):
        try:
            return zlib.decompress(super().read())     # Đọc rồi giải nén
        except zlib.error as error:                    # Không giải nén được
            raise CorruptedDataError("Du lieu nen bi hong") from error

class EncryptionDecorator(DataSourceDecorator):    # Thêm tính năng mã hóa
    def __init__(self, wrapped, key):
        if not key:                            # Khóa rỗng
            raise ValueError("Khoa khong duoc rong")
        super().__init__(wrapped)              # Lưu đối tượng được bọc
        self._key = key

    def write(self, data):
        super().write(self._xor(data))         # Mã hóa rồi ghi

    def read(self):
        return self._xor(super().read())       # Đọc rồi giải mã

    def _xor(self, data):                      # XOR từng byte với khóa, hết khóa thì lặp lại
        return bytes(byte ^ self._key[i % len(self._key)] for i, byte in enumerate(data))

class LoggingDecorator(DataSourceDecorator):   # Thêm tính năng ghi log
    def __init__(self, wrapped, log):
        super().__init__(wrapped)
        self._log = log                        # Danh sách nhận các dòng log

    def write(self, data):
        self._log.append(("write", len(data))) # Ghi log kích thước dữ liệu
        super().write(data)

    def read(self):
        data = super().read()                  # Đọc trước
        self._log.append(("read", len(data)))  # Rồi ghi log
        return data

def save_report(source, text):                 # Client: không biết source bọc những gì
    source.write(text.encode("utf-8"))         # Chuỗi thành bytes

def load_report(source):
    return source.read().decode("utf-8")       # bytes thành chuỗi
```
```python
# Code Unit test (test_data_source.py)
import pytest                                  # Công cụ chạy test
from data_source import (MemoryDataSource, CompressionDecorator, EncryptionDecorator,
                         LoggingDecorator, CorruptedDataError, save_report, load_report)

KEY = b"secret"                                # Khóa mẫu
TEXT = "Bao cao doanh thu " * 20               # Văn bản lặp lại nên nén được

@pytest.mark.parametrize("wrap", [             # 5 cách bọc
    lambda source: source,
    lambda source: CompressionDecorator(source),
    lambda source: EncryptionDecorator(source, KEY),
    lambda source: CompressionDecorator(EncryptionDecorator(source, KEY)),
    lambda source: EncryptionDecorator(CompressionDecorator(source), KEY),
])
def test_read_returns_what_was_written(wrap):  # Ghi rồi đọc ra đúng
    source = wrap(MemoryDataSource())
    save_report(source, TEXT)
    assert load_report(source) == TEXT

def test_compression_stores_smaller_data():    # Dữ liệu lưu nhỏ hơn
    memory = MemoryDataSource()
    save_report(CompressionDecorator(memory), TEXT)
    assert len(memory.stored) < len(TEXT.encode("utf-8"))

def test_encryption_does_not_store_plain_text():   # Không lưu văn bản gốc
    memory = MemoryDataSource()
    save_report(EncryptionDecorator(memory, KEY), TEXT)
    assert memory.stored != TEXT.encode("utf-8")

def test_wrapping_order_changes_what_is_logged():  # Thứ tự bọc
    outer_log, inner_log = [], []
    original_size = len(TEXT.encode("utf-8"))
    save_report(LoggingDecorator(CompressionDecorator(MemoryDataSource()), outer_log), TEXT)
    save_report(CompressionDecorator(LoggingDecorator(MemoryDataSource(), inner_log)), TEXT)
    assert outer_log == [("write", original_size)]     # Log ở ngoài: thấy dữ liệu chưa nén
    assert inner_log[0][1] < original_size             # Log ở trong: thấy dữ liệu đã nén

def test_empty_key_is_rejected():              # Khóa rỗng
    with pytest.raises(ValueError):
        EncryptionDecorator(MemoryDataSource(), b"")

def test_corrupted_data_raises_clear_error():  # Dữ liệu hỏng
    memory = MemoryDataSource()
    memory.write(b"du lieu hong")              # Ghi thẳng dữ liệu chưa nén
    with pytest.raises(CorruptedDataError):
        CompressionDecorator(memory).read()

def test_read_before_write_fails():            # Đọc khi chưa ghi
    with pytest.raises(LookupError):
        CompressionDecorator(MemoryDataSource()).read()
```


6. Facade

- Khái niệm: Facade là một structural design pattern cung cấp một interface đơn giản hóa cho một thư viện, một framework hoặc bất kỳ tập class phức tạp nào.
- Problem: Bạn phải làm cho code của mình hoạt động với rất nhiều đối tượng thuộc một thư viện hay framework phức tạp. Thông thường bạn phải tự khởi tạo tất cả các đối tượng đó, quản lý các phụ thuộc (dependency), gọi các phương thức theo đúng thứ tự, ... Hậu quả là business logic trong các class của bạn bị ràng buộc chặt (tightly coupled) với chi tiết cài đặt của các class bên thứ ba, làm code khó hiểu và khó bảo trì.
- Solution: Facade là một class cung cấp interface đơn giản cho một hệ thống con (subsystem) phức tạp gồm nhiều thành phần cùng vận hành. So với làm việc trực tiếp với subsystem, facade có thể chỉ cung cấp một phần chức năng, nhưng đó là đúng những tính năng mà client thực sự cần.
    ~ Facade rất tiện khi cần tích hợp ứng dụng với một thư viện có hàng chục tính năng mà bạn chỉ dùng một phần rất nhỏ.
    ~ Ví dụ: một ứng dụng đăng video ngắn hài hước về mèo lên mạng xã hội có thể dùng một thư viện chuyển đổi video chuyên nghiệp. Thứ ứng dụng thực sự cần chỉ là một class có duy nhất phương thức encode(filename, format). Khi tạo class đó và kết nối nó với thư viện chuyển đổi video, bạn đã có facade đầu tiên.

***6.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Facade: tòa nhà mặt tiền đứng trước một khu công nghiệp phức tạp](images/facade_building.png)

Tòa nhà mặt tiền (facade) là lối vào duy nhất của cả khu công nghiệp phức tạp phía sau. Người bên ngoài chỉ cần làm việc qua cửa này, không cần biết bên trong vận hành ra sao. Class facade cũng vậy: client gọi một interface đơn giản, còn facade lo việc điều phối các class trong hệ thống con.

+ Cách sử dụng unit test

Facade có 5 cam kết cần kiểm tra (áp dụng cho mọi bài toán). Dùng 3 tên chung: client (bên gọi), facade (lớp mặt tiền, ví dụ VideoConverter) và subsystem (các class phức tạp phía sau, ví dụ bộ đọc file, bộ mã hóa, bộ trộn âm thanh).

    - Gọi đủ các bước: một lời gọi đến facade thì mọi thành phần cần thiết của subsystem đều được gọi.
    - Đúng thứ tự: ví dụ đọc file, rồi mã hóa, rồi trộn âm thanh.
    - Truyền dữ liệu đúng: kết quả của bước trước được đưa vào bước sau.
    - Trả kết quả đơn giản: client chỉ nhận kết quả cuối, không nhận đối tượng nội bộ của subsystem.
    - Xử lý lỗi: dữ liệu sai thì ném lỗi rõ ràng, một bước hỏng thì các bước sau không chạy.

Kỹ thuật chính: thay các thành phần của subsystem bằng đối tượng giả (fake).

    - Các fake được truyền vào facade qua hàm khởi tạo.
    - Các fake cùng ghi lời gọi vào một danh sách chung (calls).
    - Chỉ cần so sánh danh sách này là biết gọi gì, theo thứ tự nào, với dữ liệu gì.
    - Nên thêm một test chạy với subsystem thật, để chắc các thành phần ghép được với nhau.

| Cam kết | Cách viết test |
|---|---|
| 1. Gọi đủ các bước | Gọi encode() một lần, kiểm tra calls có đủ các bước |
| 2. Đúng thứ tự | So sánh cả danh sách calls với thứ tự mong đợi |
| 3. Truyền dữ liệu đúng | Kiểm tra tham số mỗi fake nhận được |
| 4. Kết quả đơn giản | Kiểm tra encode() trả về đúng tên file kết quả |
| 5. Xử lý lỗi | Cho một fake ném lỗi, kiểm tra các bước sau không có trong calls |

+ Code Sample 

```python
# Code Facade (video_converter.py)
class VideoReader:                             # Subsystem 1: đọc file
    def read(self, filename):
        return "du lieu " + filename           # Mô phỏng dữ liệu đọc được

class VideoEncoder:                            # Subsystem 2: mã hóa video
    def encode(self, data, video_format):
        return "video " + video_format         # Mô phỏng video đã mã hóa

class AudioMixer:                              # Subsystem 3: trộn âm thanh và xuất file
    def mix(self, video, output_name):
        return output_name                     # Trả về tên file kết quả

class VideoConverter:                          # Facade: mặt tiền đơn giản
    SUPPORTED_FORMATS = ("mp4", "ogg")         # Các định dạng được hỗ trợ

    def __init__(self, reader, encoder, mixer):    # Nhận subsystem từ ngoài (để test thay bằng fake)
        self._reader = reader
        self._encoder = encoder
        self._mixer = mixer

    def encode(self, filename, video_format):      # Phương thức duy nhất client cần gọi
        if not filename:                           # Tên file rỗng
            raise ValueError("Ten file khong duoc rong")
        if video_format not in self.SUPPORTED_FORMATS:     # Định dạng lạ
            raise ValueError("Dinh dang khong ho tro: " + video_format)

        data = self._reader.read(filename)                     # Bước 1: đọc
        video = self._encoder.encode(data, video_format)       # Bước 2: mã hóa
        output_name = filename.rsplit(".", 1)[0] + "." + video_format   # Thay đuôi file
        return self._mixer.mix(video, output_name)             # Bước 3: trộn, trả tên file
```
```python
# Code Unit test (test_video_converter.py)
import pytest                                  # Công cụ chạy test
from video_converter import VideoReader, VideoEncoder, AudioMixer, VideoConverter

class FakeReader:                              # Bộ đọc giả
    def __init__(self, calls, error=None):
        self.calls = calls                     # Danh sách chung ghi lời gọi
        self.error = error                     # Lỗi muốn giả lập

    def read(self, filename):
        self.calls.append(("read", filename))  # Ghi lại lời gọi
        if self.error:
            raise self.error                   # Giả lập đọc thất bại
        return "du lieu " + filename

class FakeEncoder:                             # Bộ mã hóa giả
    def __init__(self, calls):
        self.calls = calls

    def encode(self, data, video_format):
        self.calls.append(("encode", data, video_format))
        return "video " + video_format

class FakeMixer:                               # Bộ trộn giả
    def __init__(self, calls):
        self.calls = calls

    def mix(self, video, output_name):
        self.calls.append(("mix", video, output_name))
        return output_name

def make_converter(calls, read_error=None):    # Hàm phụ tạo facade với 3 fake, tránh lặp code
    return VideoConverter(FakeReader(calls, read_error), FakeEncoder(calls), FakeMixer(calls))

def test_encode_runs_all_steps_in_order_with_correct_data():   # Cam kết 1, 2, 3
    calls = []
    make_converter(calls).encode("meo.ogg", "mp4")
    assert calls == [                          # Đủ bước, đúng thứ tự, đúng dữ liệu
        ("read", "meo.ogg"),
        ("encode", "du lieu meo.ogg", "mp4"),
        ("mix", "video mp4", "meo.mp4"),
    ]

def test_returns_only_the_output_filename():   # Cam kết 4: kết quả đơn giản
    assert make_converter([]).encode("meo.ogg", "mp4") == "meo.mp4"

@pytest.mark.parametrize("filename, video_format", [("", "mp4"), ("meo.ogg", "abc")])
def test_invalid_input_does_not_touch_subsystem(filename, video_format):   # Cam kết 5: dữ liệu sai
    calls = []
    with pytest.raises(ValueError):
        make_converter(calls).encode(filename, video_format)
    assert calls == []                         # Subsystem không bị gọi

def test_failed_step_stops_the_following_steps():      # Cam kết 5: một bước hỏng
    calls = []
    with pytest.raises(OSError):
        make_converter(calls, read_error=OSError("mat file")).encode("meo.ogg", "mp4")
    assert calls == [("read", "meo.ogg")]      # Không mã hóa, không trộn

def test_works_with_real_subsystem():          # Chạy với subsystem thật
    converter = VideoConverter(VideoReader(), VideoEncoder(), AudioMixer())
    assert converter.encode("meo.ogg", "mp4") == "meo.mp4"
```


***6.2 Ví dụ thực tế trong framework***
***6.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Đặt hàng online (Order Facade)

Một đơn hàng phải đi qua 4 hệ thống: kho hàng, thanh toán, vận chuyển và email. Client chỉ cần gọi một phương thức place_order(), không cần biết thứ tự các bước hay cách xử lý lỗi.

+ Yêu cầu

    - Tạo 4 class subsystem: Inventory, PaymentService, ShippingService, EmailService.
    - Tạo OrderFacade có phương thức place_order(product_id, quantity, amount, address), trả về mã vận đơn.
    - Thứ tự xử lý: giữ hàng, thu tiền, tạo vận đơn, gửi email.
    - Nâng cao 1: dữ liệu không hợp lệ thì ném ValueError và không gọi subsystem nào.
    - Nâng cao 2: thu tiền bị lỗi thì trả hàng về kho.
    - Nâng cao 3: tạo vận đơn bị lỗi thì hoàn tiền và trả hàng về kho.
    - Nâng cao 4: gửi email bị lỗi thì đơn hàng vẫn thành công.
    - Nâng cao 5: khi đặt hàng thất bại, client chỉ nhận một loại lỗi là OrderError.

+ Unit test cần có

    - Đặt hàng thành công: đủ 4 bước, đúng thứ tự.
    - Một bước bị lỗi: các bước trước đó được hoàn tác đúng.
    - Gửi email lỗi: đơn hàng vẫn thành công, không hoàn tiền.
    - Dữ liệu không hợp lệ: không subsystem nào bị gọi.
    - Chạy với subsystem thật: số lượng tồn kho giảm đúng.

```python
# Code Facade (order_facade.py)
class OutOfStockError(Exception):              # Lỗi của kho hàng
    pass

class PaymentError(Exception):                 # Lỗi thanh toán
    pass

class ShippingError(Exception):                # Lỗi vận chuyển
    pass

class OrderError(Exception):                   # Lỗi chung duy nhất mà client cần biết
    pass

class Inventory:                               # Subsystem 1: kho hàng
    def __init__(self, stock):
        self.stock = stock                     # dict: mã sản phẩm -> số lượng tồn

    def reserve(self, product_id, quantity):   # Giữ hàng
        if self.stock.get(product_id, 0) < quantity:
            raise OutOfStockError("Khong du hang")
        self.stock[product_id] -= quantity

    def release(self, product_id, quantity):   # Trả hàng về kho
        self.stock[product_id] += quantity

class PaymentService:                          # Subsystem 2: thanh toán (mô phỏng)
    def charge(self, amount):
        return "TXN-1"                         # Mã giao dịch

    def refund(self, transaction_id):          # Hoàn tiền
        pass

class ShippingService:                         # Subsystem 3: vận chuyển (mô phỏng)
    def create_shipment(self, address):
        return "SHIP-1"                        # Mã vận đơn

class EmailService:                            # Subsystem 4: email (mô phỏng)
    def send(self, message):
        pass

class OrderFacade:                             # Facade
    def __init__(self, inventory, payment, shipping, email):
        self._inventory = inventory
        self._payment = payment
        self._shipping = shipping
        self._email = email

    def place_order(self, product_id, quantity, amount, address):   # Cửa vào duy nhất
        if quantity <= 0 or amount <= 0 or not address:             # Kiểm tra trước khi làm gì
            raise ValueError("Thong tin don hang khong hop le")

        self._reserve(product_id, quantity)                  # Bước 1: giữ hàng
        try:
            tracking_code = self._pay_and_ship(amount, address)     # Bước 2 và 3
        except (PaymentError, ShippingError) as error:
            self._inventory.release(product_id, quantity)    # Hoàn tác bước 1
            raise OrderError("Dat hang that bai") from error # Đổi thành lỗi chung

        self._notify("Don hang dang giao: " + tracking_code) # Bước 4
        return tracking_code

    def _reserve(self, product_id, quantity):
        try:
            self._inventory.reserve(product_id, quantity)
        except OutOfStockError as error:
            raise OrderError("San pham het hang") from error

    def _pay_and_ship(self, amount, address):
        transaction_id = self._payment.charge(amount)        # Thu tiền
        try:
            return self._shipping.create_shipment(address)   # Tạo vận đơn
        except ShippingError:
            self._payment.refund(transaction_id)             # Hoàn tác bước thu tiền
            raise                                            # Ném tiếp cho place_order xử lý

    def _notify(self, message):
        try:
            self._email.send(message)
        except ConnectionError:                # Cố ý bỏ qua: email lỗi không được hủy đơn
            pass                               # Dự án thật nên ghi log ở đây
```
```python
# Code Unit test (test_order_facade.py)
import pytest                                  # Công cụ chạy test
from order_facade import (Inventory, PaymentService, ShippingService, EmailService,
                          OrderFacade, OrderError, OutOfStockError, PaymentError,
                          ShippingError)

class FakeSubsystem:                           # Một fake đóng cả 4 vai, ghi chung một danh sách
    def __init__(self, errors=None):
        self.calls = []                        # Các bước đã được gọi
        self.errors = errors or {}             # Bước nào cần giả lập lỗi

    def _record(self, name):
        self.calls.append(name)                # Ghi lại bước được gọi
        if name in self.errors:
            raise self.errors[name]            # Giả lập lỗi ở bước này

    def reserve(self, product_id, quantity):
        self._record("reserve")

    def release(self, product_id, quantity):
        self._record("release")

    def charge(self, amount):
        self._record("charge")
        return "T1"

    def refund(self, transaction_id):
        self._record("refund")

    def create_shipment(self, address):
        self._record("ship")
        return "S1"

    def send(self, message):
        self._record("email")

def make_facade(fake):                         # Truyền cùng một fake vào 4 vị trí
    return OrderFacade(fake, fake, fake, fake)

def place(facade):                             # Đơn hàng mẫu
    return facade.place_order("SP01", 1, 100000, "Ha Noi")

def test_successful_order_runs_all_steps_in_order():      # Đủ bước, đúng thứ tự
    fake = FakeSubsystem()
    assert place(make_facade(fake)) == "S1"
    assert fake.calls == ["reserve", "charge", "ship", "email"]

@pytest.mark.parametrize("failing_step, error, expected_calls", [
    ("reserve", OutOfStockError(), ["reserve"]),
    ("charge", PaymentError(), ["reserve", "charge", "release"]),
    ("ship", ShippingError(), ["reserve", "charge", "ship", "refund", "release"]),
])
def test_failed_step_undoes_previous_steps(failing_step, error, expected_calls):
    fake = FakeSubsystem({failing_step: error})
    with pytest.raises(OrderError):            # Client chỉ thấy OrderError
        place(make_facade(fake))
    assert fake.calls == expected_calls        # Kiểm tra đúng các bước hoàn tác

def test_email_failure_does_not_cancel_order():           # Email lỗi, đơn vẫn thành công
    fake = FakeSubsystem({"email": ConnectionError()})
    assert place(make_facade(fake)) == "S1"
    assert "refund" not in fake.calls

@pytest.mark.parametrize("quantity, amount, address", [
    (0, 100000, "Ha Noi"),                     # Số lượng sai
    (1, 0, "Ha Noi"),                          # Số tiền sai
    (1, 100000, ""),                           # Thiếu địa chỉ
])
def test_invalid_order_does_not_touch_subsystem(quantity, amount, address):
    fake = FakeSubsystem()
    with pytest.raises(ValueError):
        make_facade(fake).place_order("SP01", quantity, amount, address)
    assert fake.calls == []                    # Không subsystem nào bị gọi

def test_real_subsystem_reduces_stock():       # Chạy với subsystem thật
    inventory = Inventory({"SP01": 5})
    facade = OrderFacade(inventory, PaymentService(), ShippingService(), EmailService())
    assert place(facade) == "SHIP-1"
    assert inventory.stock["SP01"] == 4        # Tồn kho giảm từ 5 còn 4
```

7. Strategy

- Khái niệm: Strategy là một behavioral design pattern cho phép định nghĩa một họ thuật toán, đặt mỗi thuật toán vào một class riêng và làm cho các đối tượng của chúng có thể thay thế cho nhau.
- Problem: Bạn làm một ứng dụng dẫn đường cho khách du lịch, tính năng được yêu cầu nhiều là tự động lập lộ trình. Phiên bản đầu chỉ tìm được đường cho ô tô, sau đó bạn thêm đường đi bộ, rồi phương tiện công cộng, và còn dự định thêm đường cho xe đạp, lộ trình qua các điểm tham quan.
    ~ Mỗi lần thêm một thuật toán tìm đường, class chính của trình dẫn đường lại phình to gấp đôi và ngày càng khó bảo trì.
    ~ Sửa một thuật toán, dù chỉ là lỗi nhỏ, cũng ảnh hưởng cả class, dễ làm hỏng phần code đang chạy tốt.
    ~ Làm việc nhóm kém hiệu quả: nhiều người cùng sửa một class khổng lồ nên tốn thời gian giải quyết merge conflict.
- Solution: Lấy class đang làm một việc theo nhiều cách khác nhau, tách từng thuật toán ra thành các class riêng gọi là strategy.
    ~ Class gốc, gọi là context, có một trường lưu tham chiếu đến một strategy và ủy quyền (delegate) công việc cho nó thay vì tự làm.
    ~ Context không tự chọn thuật toán. Client truyền strategy mong muốn vào context.
    ~ Context làm việc với mọi strategy qua cùng một interface chung, chỉ có một phương thức để chạy thuật toán. Nhờ vậy có thể thêm hoặc sửa thuật toán mà không đổi code của context hay các strategy khác.
    ~ Ví dụ: mỗi thuật toán tìm đường là một class có phương thức buildRoute(), nhận điểm xuất phát và điểm đến, trả về danh sách các điểm mốc (checkpoint). Class dẫn đường chính chỉ vẽ các điểm mốc lên bản đồ, và có phương thức đổi strategy để các nút bấm trên giao diện chọn cách tìm đường khác.

***7.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh

![Strategy: người chơi golf chọn gậy phù hợp với từng tình huống](images/strategy_golf.png)

Chọn gậy golf: cùng một người chơi và cùng mục tiêu đưa bóng vào lỗ, nhưng mỗi tình huống họ chọn một loại gậy khác. Người chơi giống context, mỗi cây gậy giống một strategy: đổi cách làm mà không phải đổi người làm.

![Strategy: Navigator dùng interface RouteStrategy với các cách tìm đường khác nhau](images/strategy_navigator.png)

Ứng dụng dẫn đường: Navigator (context) giữ tham chiếu đến một RouteStrategy và giao việc tìm đường cho nó. RoadStrategy, WalkingStrategy và PublicTransportStrategy cài đặt cùng interface, nên có thể thay thế cho nhau mà không sửa Navigator.

+ Cách sử dụng unit test

Strategy có 5 cam kết cần kiểm tra (áp dụng cho mọi bài toán). Dùng 3 tên chung: context (class sử dụng, ví dụ Navigator), strategy (interface chung, ví dụ RouteStrategy) và concrete strategy (thuật toán cụ thể, ví dụ WalkingStrategy).

    - Mỗi strategy tính đúng: test riêng từng thuật toán, không cần context.
    - Context ủy quyền đúng: context gọi strategy đang chọn đúng 1 lần, với đúng tham số, và trả nguyên kết quả.
    - Đổi strategy được lúc runtime: đổi xong thì lời gọi sau dùng strategy mới, strategy cũ không bị gọi nữa.
    - Các strategy thay thế được cho nhau: mọi strategy nhận cùng tham số và trả cùng kiểu kết quả.
    - Thiếu strategy thì báo lỗi rõ ràng: không âm thầm trả None.

Kỹ thuật chính: tách việc test thành hai phần.

    - Test thuật toán: gọi thẳng concrete strategy và so sánh kết quả.
    - Test context: thay strategy bằng đối tượng giả (fake) ghi lại tham số nhận được, nên test context không phụ thuộc vào thuật toán thật.

| Cam kết | Cách viết test |
|---|---|
| 1. Strategy tính đúng | Gọi buildRoute() của từng strategy, so sánh danh sách điểm mốc |
| 2. Ủy quyền đúng | Truyền fake vào context, kiểm tra tham số, số lần gọi và kết quả |
| 3. Đổi lúc runtime | Gọi với fake A, đổi sang fake B, gọi lại, kiểm tra mỗi fake được gọi 1 lần |
| 4. Thay thế được | Dùng parametrize chạy cùng một test với mọi strategy |
| 5. Thiếu strategy | Tạo context với None, dùng pytest.raises |

+ Code Sample 

```python
# Code Strategy (navigator.py)
class RouteStrategy:                           # Strategy: interface chung
    def build_route(self, origin, destination):
        raise NotImplementedError              # Class con bắt buộc ghi đè

class RoadStrategy(RouteStrategy):             # Cách 1: đi ô tô
    def build_route(self, origin, destination):
        return [origin, "duong quoc lo", destination]   # Danh sách các điểm mốc

class WalkingStrategy(RouteStrategy):          # Cách 2: đi bộ
    def build_route(self, origin, destination):
        return [origin, "duong di bo", destination]

class PublicTransportStrategy(RouteStrategy):  # Cách 3: phương tiện công cộng
    def build_route(self, origin, destination):
        return [origin, "tram xe buyt", destination]

class Navigator:                               # Context
    def __init__(self, strategy):              # Nhận strategy từ bên ngoài
        self.set_strategy(strategy)            # Dùng chung phần kiểm tra

    def set_strategy(self, strategy):          # Đổi cách tìm đường lúc đang chạy
        if strategy is None:                   # Thiếu strategy
            raise ValueError("Phai chon cach tim duong")
        self._strategy = strategy              # Giữ tham chiếu đến strategy

    def build_route(self, origin, destination):
        return self._strategy.build_route(origin, destination)   # Ủy quyền, không tự tính
```
```python
# Code Unit test (test_navigator.py)
import pytest                                  # Công cụ chạy test
from navigator import (RouteStrategy, RoadStrategy, WalkingStrategy,
                       PublicTransportStrategy, Navigator)

class FakeStrategy(RouteStrategy):             # Strategy giả
    def __init__(self, name):
        self.name = name                       # Kết quả giả để nhận biết
        self.calls = []                        # Ghi lại tham số đã nhận

    def build_route(self, origin, destination):
        self.calls.append((origin, destination))
        return self.name

@pytest.mark.parametrize("strategy, middle", [
    (RoadStrategy(), "duong quoc lo"),
    (WalkingStrategy(), "duong di bo"),
    (PublicTransportStrategy(), "tram xe buyt"),
])
def test_each_strategy_builds_its_own_route(strategy, middle):   # Cam kết 1: tính đúng
    assert strategy.build_route("A", "B") == ["A", middle, "B"]

def test_context_delegates_to_strategy_once():                   # Cam kết 2: ủy quyền đúng
    fake = FakeStrategy("ket qua")
    result = Navigator(fake).build_route("A", "B")
    assert fake.calls == [("A", "B")]          # Gọi 1 lần, đúng tham số
    assert result == "ket qua"                 # Trả nguyên kết quả

def test_switching_strategy_changes_who_does_the_work():         # Cam kết 3: đổi lúc runtime
    walking = FakeStrategy("di bo")
    road = FakeStrategy("o to")
    navigator = Navigator(walking)             # Bắt đầu với đi bộ
    first = navigator.build_route("A", "B")
    navigator.set_strategy(road)               # Đổi sang ô tô
    second = navigator.build_route("A", "B")
    assert (first, second) == ("di bo", "o to")
    assert walking.calls == [("A", "B")]       # Strategy cũ không bị gọi thêm
    assert road.calls == [("A", "B")]

@pytest.mark.parametrize("strategy", [
    RoadStrategy(), WalkingStrategy(), PublicTransportStrategy(),
])
def test_all_strategies_are_interchangeable(strategy):           # Cam kết 4: thay thế được
    route = Navigator(strategy).build_route("A", "B")
    assert route[0] == "A"                     # Luôn bắt đầu ở điểm xuất phát
    assert route[-1] == "B"                    # Luôn kết thúc ở điểm đến

def test_missing_strategy_is_rejected():                         # Cam kết 5: thiếu strategy
    with pytest.raises(ValueError):
        Navigator(None)
    with pytest.raises(ValueError):
        Navigator(RoadStrategy()).set_strategy(None)

def test_base_strategy_has_no_algorithm():                       # Class cơ sở không tự tính được
    with pytest.raises(NotImplementedError):
        RouteStrategy().build_route("A", "B")
```

***7.2 Ví dụ thực tế trong framework***
***7.3 Bài tập nâng cao: code và unit test***

+ Đề bài: Tính giảm giá khi thanh toán (Discount Strategy)

Cửa hàng có nhiều chương trình giảm giá và thay đổi thường xuyên. Cần thêm được chương trình mới mà không sửa class thanh toán, và không dùng chuỗi if/else để chọn cách tính.

+ Yêu cầu

    - Tạo interface chung DiscountStrategy có phương thức apply(total), trả về số tiền phải trả.
    - Tạo 3 strategy: NoDiscount (không giảm), PercentDiscount (giảm theo phần trăm) và FixedDiscount (giảm số tiền cố định).
    - Tạo context Checkout có phương thức final_price(total) và set_strategy(strategy) để đổi strategy lúc runtime.
    - Nâng cao 1: giảm số tiền cố định không làm số tiền phải trả bị âm.
    - Nâng cao 2: ThresholdDiscount chỉ áp dụng giảm giá khi đơn hàng đạt mức tối thiểu.
    - Nâng cao 3: hàm find_best_discount(strategies, total) trả về tên chương trình có số tiền phải trả thấp nhất.
    - Nâng cao 4: dữ liệu không hợp lệ (phần trăm ngoài 0 đến 100, số tiền âm, thiếu strategy) thì ném ValueError.

+ Unit test cần có

    - Mỗi strategy tính đúng số tiền phải trả.
    - Kiểm tra giá trị biên: ngay dưới và đúng mức tối thiểu của ThresholdDiscount.
    - Đổi strategy lúc runtime thì số tiền phải trả thay đổi.
    - Chương trình tốt nhất thay đổi theo tổng tiền của đơn hàng.
    - Các dữ liệu không hợp lệ đều bị từ chối.

8. Observer

- Khái niệm: Observer (còn gọi là Event-Subscriber, Listener) là một behavioral design pattern cho phép định nghĩa một cơ chế đăng ký (subscription mechanism) để thông báo cho nhiều đối tượng về mọi sự kiện xảy ra với đối tượng mà chúng đang theo dõi.
- Problem: Có hai loại đối tượng là Customer (khách hàng) và Store (cửa hàng). Khách hàng rất quan tâm đến một sản phẩm (ví dụ mẫu iPhone mới) sắp có ở cửa hàng.
    ~ Nếu khách ngày nào cũng đến kiểm tra thì khi hàng còn đang trên đường về, phần lớn chuyến đi là vô ích.
    ~ Nếu cửa hàng gửi email cho tất cả khách mỗi khi có sản phẩm mới (có thể bị xem là spam) thì làm phiền những người không quan tâm.
    ~ Mâu thuẫn: hoặc khách tốn thời gian kiểm tra hàng, hoặc cửa hàng tốn tài nguyên thông báo nhầm đối tượng.
- Solution: Đối tượng có trạng thái đáng quan tâm và thông báo khi nó thay đổi gọi là publisher (subject). Các đối tượng muốn theo dõi gọi là subscriber.
    ~ Thêm cơ chế đăng ký vào class publisher để từng đối tượng subscribe hoặc unsubscribe. Cơ chế gồm một mảng lưu tham chiếu đến các subscriber và vài phương thức public để thêm, xóa subscriber.
    ~ Khi có sự kiện quan trọng, publisher duyệt danh sách subscriber và gọi phương thức thông báo của từng đối tượng.
    ~ Mọi subscriber cài đặt cùng một interface và publisher chỉ giao tiếp qua interface đó, nên không bị ràng buộc (couple) với các class subscriber cụ thể. Interface khai báo phương thức thông báo kèm tham số để truyền dữ liệu về sự kiện.
    ~ Nếu có nhiều loại publisher, có thể cho chúng theo cùng một interface gồm các phương thức đăng ký, để subscriber theo dõi được mà không phụ thuộc vào class cụ thể của publisher.

***1.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh
+ Cách sử dụng unit test
+ Code Sample 
***2.2 Ví dụ thực tế trong framework***
***2.3 Bài tập nâng cao: code và unit test***

9. State

- Khái niệm: State là một behavioral design pattern cho phép một đối tượng thay đổi hành vi khi trạng thái bên trong của nó thay đổi. Nhìn từ bên ngoài, đối tượng như thể đã đổi class.
- Problem: Mẫu State liên quan mật thiết đến máy trạng thái hữu hạn (Finite-State Machine): tại mỗi thời điểm, chương trình ở một trong một số hữu hạn trạng thái, mỗi trạng thái có hành vi khác nhau, và việc chuyển trạng thái (transition) theo các quy tắc định sẵn.
    ~ Ví dụ class Document có 3 trạng thái: Draft (bản nháp), Moderation (chờ kiểm duyệt), Published (đã xuất bản). Phương thức publish() ở Draft thì chuyển tài liệu sang chờ kiểm duyệt; ở Moderation thì công khai tài liệu, chỉ khi người dùng là quản trị viên; ở Published thì không làm gì.
    ~ Cách làm thường gặp là dùng nhiều câu lệnh if hoặc switch để chọn hành vi theo trạng thái hiện tại.
    ~ Khi thêm nhiều trạng thái và hành vi, hầu hết phương thức chứa các khối điều kiện khổng lồ. Thay đổi logic chuyển trạng thái có thể phải sửa điều kiện ở mọi phương thức nên rất khó bảo trì.
    ~ Lúc thiết kế khó dự đoán hết trạng thái và phép chuyển, nên máy trạng thái gọn ban đầu dần phình to thành mớ hỗn độn.
- Solution: Tạo class riêng cho mỗi trạng thái và tách hành vi của từng trạng thái vào class đó.
    ~ Đối tượng gốc, gọi là context, lưu tham chiếu đến đối tượng trạng thái hiện tại và ủy quyền (delegate) công việc liên quan đến trạng thái cho nó.
    ~ Muốn chuyển trạng thái thì thay đối tượng trạng thái đang hoạt động bằng đối tượng khác. Để làm được, mọi class trạng thái phải theo cùng một interface và context làm việc với chúng qua interface đó.
    ~ Khác với Strategy: các trạng thái có thể biết về nhau và tự khởi động việc chuyển trạng thái, còn các strategy gần như không biết về nhau.

***1.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh
+ Cách sử dụng unit test
+ Code Sample 
***2.2 Ví dụ thực tế trong framework***
***2.3 Bài tập nâng cao: code và unit test***

10. Command

- Khái niệm: Command (còn gọi là Action, Transaction) là một behavioral design pattern biến một yêu cầu (request) thành một đối tượng độc lập chứa toàn bộ thông tin về yêu cầu đó. Nhờ vậy có thể truyền yêu cầu như đối số của phương thức, trì hoãn hoặc xếp hàng đợi việc thực thi, và hỗ trợ hoàn tác (undo).
- Problem: Bạn làm một ứng dụng soạn thảo văn bản, có class Button dùng cho các nút trên thanh công cụ và trong hộp thoại. Các nút trông giống nhau nhưng làm việc khác nhau.
    ~ Nếu mỗi chỗ dùng nút tạo một subclass để xử lý nhấp chuột thì số subclass rất lớn, và sửa class Button có thể làm hỏng code trong các subclass. Code giao diện (GUI) bị phụ thuộc vào code business logic vốn hay thay đổi.
    ~ Một thao tác như sao chép được gọi từ nhiều nơi (nút Copy, menu ngữ cảnh, Ctrl+C), nên phải lặp code ở nhiều class hoặc để menu phụ thuộc vào nút.
- Solution: Theo nguyên tắc phân tách mối quan tâm (separation of concerns), đối tượng GUI không gửi yêu cầu trực tiếp đến đối tượng business logic. Toàn bộ chi tiết của yêu cầu (đối tượng được gọi, tên phương thức, danh sách đối số) được tách vào một class command có một phương thức duy nhất để kích hoạt.
    ~ Command là cầu nối giữa GUI và business logic. Đối tượng GUI chỉ kích hoạt command, không cần biết ai nhận và xử lý ra sao.
    ~ Các command cài đặt cùng một interface, thường chỉ có phương thức execute() không tham số. Nhờ đó bên gửi (sender) không bị ràng buộc với class command cụ thể và có thể đổi command lúc runtime.
    ~ Vì execute() không có tham số, command phải được cấu hình sẵn dữ liệu hoặc tự lấy được dữ liệu.
    ~ Trong trình soạn thảo, class Button chỉ cần một trường lưu tham chiếu đến command và chạy command đó khi được nhấp. Nút, menu, phím tắt của cùng một thao tác gắn với cùng một command nên không lặp code.

***1.1 Ví dụ thực tế bằng hình ảnh, cách sử dụng unit test, và code example***
+ Ví dụ thực tế bằng hình ảnh
+ Cách sử dụng unit test
+ Code Sample 
***2.2 Ví dụ thực tế trong framework***
***2.3 Bài tập nâng cao: code và unit test***