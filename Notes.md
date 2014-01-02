### Postgres ###

* [pg: kernel resources](http://www.postgresql.org/docs/current/static/kernel-resources.html)
* [pg: resources consumption](http://www.postgresql.org/docs/9.3/static/runtime-config-resource.html)
* [pg: wal_configuration](http://www.postgresql.org/docs/9.3/static/wal-configuration.html)
* [pg: wal runtime](http://www.postgresql.org/docs/9.3/static/runtime-config-wal.html)
* [pg: logging](http://www.postgresql.org/docs/9.1/static/runtime-config-logging.html)
* [pg wiki: tuning](http://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server)

* [pg conf: parameters] (http://www.pgcon.org/2008/schedule/events/104.en.html)
* [pg conf: performance] (http://www.pgcon.org/2011/schedule/events/336.en.html)

* [InterMine public doc] (http://intermine.readthedocs.org/en/latest/system-requirements/software/postgres/postgres/)
* [performance book] (https://www.packtpub.com/article/server-configuration-tuning-postgresql)

### InterMine ###
* [radek's guide to intermine set up](http://intrac.flymine.org/wiki/0toHero)

### Linux ###
* [memory usage](http://www.cyberciti.biz/faq/linux-check-memory-usage/)
* [performance testing] (http://nonfunctionaltestingtools.blogspot.co.uk/)

### Java ###
* [Java resources] (http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html)
* [ANT_OPTS] (http://javahowto.blogspot.co.uk/2006/06/6-common-errors-in-setting-java-heap.html)

<table>
<tr><td>XX:SoftRefLRUPolicyMSPerMB<td>
<em>
Starting with 1.3.1, softly reachable objects will remain alive for some amount of time after the last time they were referenced. The default value is one second of lifetime per free megabyte in the heap. This value can be adjusted using the -XX:SoftRefLRUPolicyMSPerMB flag, which accepts integer values representing milliseconds. For example, to change the value from one second to 2.5 seconds, use this flag:

-XX:SoftRefLRUPolicyMSPerMB=2500

The Java HotSpot Server VM uses the maximum possible heap size (as set with the -Xmx option) to calculate free space remaining.
The Java Hotspot Client VM uses the current heap size to calculate the free space.

This means that the general tendency is for the Server VM to grow the heap rather than flush soft references, and -Xmx therefore has a significant effect on when soft references are garbage collected.
On the other hand, the Client VM will have a greater tendency to flush soft references rather than grow the heap.

The behavior described above is true for 1.3.1 through Java SE 6 versions of the Java HotSpot VMs. This behavior is not part of the VM specification, however, and is subject to change in future releases. Likewise the -XX:SoftRefLRUPolicyMSPerMB flag is not guaranteed to be present in any given release.

[ref] (http://www.oracle.com/technetwork/java/hotspotfaq-138619.html)
</em>
</tr>
<table>


### Tools ###
* [markdown guide](https://help.github.com/articles/github-flavored-markdown)
* [more markdown (Fireball)](http://daringfireball.net/projects/markdown/syntax)

