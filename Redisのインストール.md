* CentOS 6
<pre><notextile>
$ sudo yum install redis
$ sudo /sbin/chkconfig redis on
$ sudo /etc/init.d/redis start
</notextile></pre>

* CentOS 7
<pre><notextile>
$ sudo yum install redis
$ sudo systemctl enable redis
$ sudo systemctl start redis
</notextile></pre>