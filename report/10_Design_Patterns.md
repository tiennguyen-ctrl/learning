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







3. Builder
4. Adapter
5. Decorator
6. Facade
7. Strategy
8. Observer
9. State
10. Command