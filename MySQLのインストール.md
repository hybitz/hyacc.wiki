### インストール

* CentOS 6
<pre><notextile>
$ sudo yum install mysql mysql-server
$ sudo chkconfig mysqld on
$ sudo /etc/init.d/mysqld start
$ sudo mysql_secure_installation
</notextile></pre>

* CentOS 7
<pre><notextile>
$ sudo yum install mariadb mariadb-server
$ sudo systemctl enable mariadb
$ sudo systemctl start mariadb
$ sudo mysql_secure_installation
</notextile></pre>

### 設定

* CentOS 6
<pre><notextile>
$ sudo vi /etc/my.cnf
</notextile></pre>
 * <pre>
[mysqld]
character-set-server = utf8 # 追記
</pre>
 * <pre>
[mysql]
default-character-set = utf8 # 追記
</pre>
* <pre><notextile>
$ sudo /etc/init.d/mysqld restart
</notextile></pre>

* CentOS 7
<pre>
$ sudo vi /etc/my.cnf
</pre>
  * <pre>
[mysqld]
character-set-server = utf8 # 追記
</pre>
 * <pre>
[client]
default-character-set = utf8 # 追記
</pre>
* <pre><notextile>
$ sudo systemctl restart mariadb
</notextile></pre>
