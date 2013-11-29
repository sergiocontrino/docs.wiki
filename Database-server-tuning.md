### Tuning database parameters

For optimum performance. Read http://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server for more information.
<table>
<tr><td>shared_buffers 	<td>Set to around 1/4 or more of total RAM (config SHMMAX first)
<tr><td>temp_buffers 	<td>Set to around 80MB
<tr><td>work_mem 	<td>Set to around 500MB but not more than 1/10 of available RAM
<tr><td>maintenance_work_mem 	<td>Set to around 3000MB but not more than 1/5 of available RAM
<tr><td>default_statistics_target 	<td>Set to around 250
<tr><td>random_page_cost 	<td>Set to around 2.0, rather than 4.0
<tr><td>effective_cache_size 	<td>Set to about 1/2 - 3/4 the amount of RAM in the computer
<tr><td>geqo_threshold 	<td>Set to 14
<tr><td>from_collapse_limit 	<td>Set to 14
<tr><td>join_collapse_limit 	<td>Set to 14
<tr><td>max_locks_per_transaction 	<td>Set to 640
</table>
