* CentOS 6
<pre><notextile>
$ sudo yum install memcached
$ sudo /sbin/chkconfig memcached on
$ sudo /etc/init.d/memcached start
</notextile></pre>

* CentOS 7
<pre><notextile>
$ sudo yum install memcached
$ sudo systemctl enable memcached
$ sudo systemctl start memcached
</notextile></pre>