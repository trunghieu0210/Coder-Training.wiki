***[Developer] Cuozg - 10/08/2024***

**HOT FIX**
 - Fix save vật phẩm cất trong cóp xe.
 - Fix lệnh /sonxe cho Mechanic.
 - Fix /company cho Faction Company.
 - Fix Medic chấp nhận người chơi đã chết.
 - Fix /medics giờ đây có thể xem người chơi đã chết.
 bonus: /medicfind dành cho Medic, làm việc hiệu quả hơn.

**[LIGHT VERIFY 2.0]**
 - Xác minh discord giờ đây là bắt buộc, khi bạn tham gia bạn sẽ thấy 1 dialog yêu càu xác minh. Chỉ cần ra discord xác minh sau đó bấm "Xác nhận" là có thể chơi game ( không cần thoát game ).
 - Role sẽ được cập nhật theo dữ liệu trong game, ví dụ khi bạn là Faction PD bạn sẽ tự động được cập nhật role Police.
 - Logs giờ đây sẽ tag trực tiếp discord người chơi, quản lí account tránh clone account.

**[DEATH & MEDIC]**
 - Thời gian chờ chấp nhận chết là 500s
 - Fix medic chấp nhận chết, khi bạn bị thương & chết medic có thể cứu nếu /chapnhan chet số tiền phải trả là $5,000 còn nếu được cứu thì là 500.
 - UPDATE lệnh medic find cho Faction Medic.
 - UPDATE fix /medics xem danh sách người gọi cấp cứu.
 - UPDATE Vật phẩm vũ khí sẽ không mất nếu được cứu từ Medic.

**[GANG LOCKER]**
 - Người chơi Leader(rank 6) sử dụng (/adjust safe) để đặt Locker.
 - Locker đồng bộ Inventory, có thể cất các vật phẩm cho phép ( ngoại trừ ID-Card,GPS,Phone ).
 - Sử dụng /fdeposit và fwithdraw để rút & gửi tiền vào Locker.

**[DEALER WEAPON]**

 - Người chơi Leader sẽ là người trực tiếp đặt hàng vũ khí, sử dụng /xxxxxx để gọi và đặt hàng.
   Khi bắt đầu đơn hàng người chơi Leader sẽ được cấp 1 chiếc xe Bobcat và đi đến địa điểm Checkpoint cố định để vận chuyển súng, các thành viên có thể tham gia.
   Số thùng hàng được tạo ra tương ứng với số deal mà Leader đã thêm ở menu oder. Người chơi bấm Y để cầm thùng hàng và để lên xe.
   Sau khi người chơi vận chuyển về hood, bấm 'Y' và đặt tất cả thùng ở gần Safe gangs để được phép unbox thùng súng.
   Chuyến deal sẽ bắt đầu tính thời gian 40 phút, nếu trong vòng 40p người chơi không unbox, vận chuyển toàn bộ chuyến deal coi như mất, trong trường hợp đang unbox mà hết thời gian các thùng chưa unbox sẽ mất.
##
***[Developer] Cuozg - 11/08/2024***

**FAST FIX 2.0**

**[Injured]**
- Update fix Injured, khi dưới 20 máu sẽ về trạng thái bị thương.
- Khi bị bắn thêm 2 viên hoặc đấm 5 cái sẽ về trạng thái 'dead'.
- Không auto spam về viện mà sẽ phải đợi bác sĩ đến cứu hoặc chấp nhận chết (500s).

**[Nametag Light 2.0]**
- Khi nhận sát thương sẽ hiện máu và nametag đỏ.
- Sau 3s không nhận sát thương sẽ về lại bình thường.

**[Vehicle Gang]**
  - fix /dvrespawn không cho Leader gangs & Faction sử dụng, tất cả phương tiện phải được giữ gìn và tương tác với Mechanic.
##
***[Developer] Cuozg - 13/08/2024***

**[TRUCKER]**
- Sắp tới Job trucker sẽ remake và tồn tại song song với job Trucker hiện tại, Trucker hiện tại sẽ thay đổi để phù hợp với người chơi mới.
- Phương tiện giờ đây sẽ là Mule.
- Xóa bỏ Attach Object thùng hàng.
- Xóa bỏ loading tải hàng, lấy hàng.

**[ROB ATM]**
- Tất cả các ATM tại Los Santos đều có thể cướp, yêu cầu tối thiểu là có 1 khẩu súng và & 2 cảnh sát hoạt động.
- Sau khi cướp các chức năng /payday hay /atm sẽ không thể sử dụng tại ATM đó cho đến khi nó được restore.
- Số tiền cướp sẽ random từ $1.000-$3.000.

**[FURNITURE]**
- /furniture buy - để mua nội thất.
- /furniture list - để xem danh sách nội thất đang sở hữu & chỉnh sửa & xóa.
- /furniture near - để xem nội thất đang ở gần trong khoảng cách 5 mét.
- /editf #ID Furniture - để chỉnh sửa một nội thất.
- Bạn sẽ thõa sức sáng tạo theo ý tưởng của riêng mình các Object sẽ được cập nhật, bản 1.0.5 sắp tới sẽ có chức năng set Texture.
##
***[Developer] Cuozg - 14/08/2024***

**[ ACCESSORY SHOP UPDATE ]**
- Mở bán các phụ kiện như nón đồng hồ & kính v.v.
- /buyaccessory - mua phụ kiện tại cửa hàng.
- /myacc - để xem danh sách phụ kiện & chỉnh sửa.

 **[ FIX LỖI BUG OBJECT FURNITURE ]**
- Giảm giá nội thất xuống, các nội thất có giá từ $320-$3000.
- /furniture - reload để reset lại các object ( chỉ sử dụng khi gặp vấn đề).
##
***[ SERVER CHANGE ] Dylann - 02/02/2025***

**[ FIX SYSTEM ]**
- LOCK Dealer Weapon
- FIX Giá trị tiền IC Cash
- FIX Giá tiền các Job

**[ ADD ]**
- ADD Vip Lounge + Garage Vip
- ADD /vutbo rac (JOB Trashman)
- ADD Turf Gang (Khu chiếm đóng)