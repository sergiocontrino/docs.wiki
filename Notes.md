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
* [Installing on Ubuntu] (https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get)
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

<table>
<tr><td>server</td> 	<td>Sets the HotSpot JVM type to server (larger default size for heap, parallel garbage collection, optimizes code more agressively at run time). If not specified, the JVM might choose this anyway based on machine type.
<tr><td>XX:MaxPermSize</td><td> 	Size of the Permanent Generation. Stores classes, methods, internalized strings, objects used by the VM and never deallocated. Increase if you load many classes. [Default = 96m]
<tr><td>Xmx </td><td>	The maximum Java heap size. [Default for 64 bit Linux = 50% of available physical memory up to 2 GB]
<tr><td>Xms </td><td>	The initial and minimum Java heap size. [Default in server mode = 25% of the amount of free physical memory in the system, up to 64 MB and at least 8 MB]
<tr><td>XX:+UseParallelGC </td><td>	Use parallel garbage collection (multiple threads) for scavenges.
<tr><td>XX:SoftRefLRUPolicyMSPerMB </td><td>	Sets the amount of time (in ms) a softly reachable object (soft reference) remains alive after it was last referenced per Mb of free heap space. [Default = 1 second per free Mb in the heap]
<tr><td>XX:MaxHeapFreeRatio </td><td>	Maximum percentage of heap free after GC to avoid shrinking. [Default = 70]
</table>


### Tools ###
* [markdown guide](https://help.github.com/articles/github-flavored-markdown)
* [more markdown (Fireball)](http://daringfireball.net/projects/markdown/syntax)

