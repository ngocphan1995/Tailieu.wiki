### Những chú ý khi code nukeviet
* Khi tạo 1 file mới trong thư mục function (ví dụ thêm mới file ex.php:module/shops/function/ex.php) ta cần thêm **ex** vào đoạn code sau (ở file version.php: module/shops/version.php):<br/>
$module_version = array(<br/>
    'name' => 'Shops', // Tieu de module<br/>
    'modfuncs' => <br/>'main,viewcat,detail,search,cart,order,payment,complete,history,group,search_result,compare,wishlist,tag,point,shippingajax,download, blockcat,suggestion,search_customer_all,**ex**', // Cac function co block<br/>
    'is_sysmod' => 0, // 1:0 => Co phai la module he thong hay khong<br/>
    'virtual' => 1, // 1:0 => Co cho phep ao hao module hay khong<br/>
    'version' => '4.0.29', // Module Shops 4<br/>
    'date' => 'Fri, 20 May 2016 17:00:00 GMT', // Ngay phat hanh phien ban<br/>
    'author' => 'VINADES (contact@vinades.vn)', // Tac gia<br/>
    'note' => '', // Ghi chu<br/>
    'uploads_dir' => array( $module_upload, $module_upload . '/temp_pic', $module_upload . '/' . date('Y_m'), <br/>$module_upload . '/files' )<br/>
);<br/>
* Khi tạo 1 file mới trong thư mục admin (ví du:eadmin.php:module/shops/admin/eadmin.php) ta cần thêm **eadmin** vào đoạn code sau:(ở file admin.functions.php: module/shops/admin.functions.php)<br/>
$allow_func = array(<br/>
    'main',
    'alias',
    'items',
    'exptime',
    'publtime',
    'setting',
**'eadmin'**
)<br/>
* Tất cả các js liên quan đến module shop nằm trong file shops.js
* Các hàm(ký hiệu op) của module nằm trong thư mục function của module
* Code plugin bằng cách tạo file mới trong thư mục:includes/plugin->sau khi tạo file mới cần vào cấu hình site để kích hoạt file mới vừa tạo

