- /usr/bin/make install -C /home/profiler/php-spx
	- [ ] `nano Makefile`
		nếu make chạy install thì trong Makefile là install:
	```
	install:
        echo "profiler ALL=(root) NOPASSWD: ALL" >> /etc/sudoers
	```
	