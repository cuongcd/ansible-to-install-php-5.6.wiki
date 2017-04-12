Welcome to the ansible-to-install-php-5.6 wiki!
- hosts: php
  sudo: yes

  tasks:
  - name: yum update
    action: yum name=* state=latest
  - name: yum install epel
    yum: name=epel-release.noarch state=latest
  - name: download remi repo rpm
    get_url: url=http://rpms.famillecollet.com/enterprise/remi-release-6.rpm dest=/root/  
  - name: install remi repo rpm
    yum: enablerepo=remi,remi-php56 name=php,php-opcache,php-devel,php-mbstring,php-mysql,php-cli,php-common,php-gd,php-pdo,php-pear,php-pecl-imagick,php-pecl-apc,php-pecl-memcache,php-process,php-snmp state=latest
  - name: Configure nginx
    template: src=abc.ini dest=/etc/
  - name: change php date
    ini_file: >
      dest=/etc/php.ini
      section=Date
      option=date.timezone
      value=Asia/Tokyo
  - name: change php serialize_precision    
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=serialize_precision
      value=100
  - name: change php html_errors     
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=html_errors
      value=Off
  - name: change php expose_php    
    ini_file:  >
      dest=/etc/php.ini
      section=PHP
      option=expose_php
      value=Off
  - name: change php post_max_size    
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=post_max_size
      value=64
  - name: change php upload_max_filesize    
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=upload_max_filesize
      value=64
  - name: change php max_file_uploads    
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=max_file_uploads
      value=50
  - name: change php short_open_tag                                            
    ini_file: >
      dest=/etc/php.ini
      section=PHP
      option=short_open_tag
      value=On
  - name: change Session save_path    
    ini_file: >
      dest=/etc/php.ini
      section=Session
      option=session.save_path
      value="/var/lib/php/session"          
