first i`m so sorry for my poor english.

<br>
We are from the the Hermes team. Hermes is a project base on lucene 3.5 and solr 3.5.<br>
Hermes process 100 billions documents per day,2000 billions document for total days (two month). Nowadays our single cluster index size is over then 200Tb,total size is 600T. We use lucene to speed up the big data warehouse .to reduce the analysis response time, for example filter like this age=32 and keywords like 'lucene'  or do some thing like count ,sum,order by group by and so on.<br>
	hermes could filter a data form 1000billions in 1 secondes.10billions data`s order by taken 10s,10billions data`s group by thaken 15 s,10 billions days`s sum,avg,max,min stat taken 30 s<br>
	For those purpose,We made lots of improve base on lucene and solr , nowadays lucene has change so much since version 4.10, the coding has change so much.so we don`t want to commit our code to lucene .only to introduce our imporve base on luene 3.5,and introduce how hermes can process 100billions documents per day on 32 Physical Machines.we think it may be helpfull for some people who have the similary sense .<br>
<br>
<br>
First level index(tii)，Loading by Demand<br>
Original:<br>
1.	.tii file is load to ram by TermInfosReaderIndex<br>
2.	that may quite slowly by first open Index<br>
3.	the index need open by Persistence,once open it ,nevel close it.<br>
4.	this cause will limit the number of the index.when we have thouthand of index,that will Impossible.<br>
Our improve:<br>
1.	Loading by Demand,not all fields need to load into memory <br>
2.	we modify the method getIndexOffset(dichotomy) on disk, not on memory,but we use lru cache to speed up it.<br>
3.	getIndexOffset on disk can save lots of memory,and can reduce times when open a index<br>
4.	hermes often open different index for dirrerent Business; when the index is not often to used ,we will to close it.(manage by lru)<br>
5.	such this my 1 Physical Machine can store over then 100000 number of index.<br>
Solve the problem:<br>
1.	hermes need to store over then 1000billons documents,we have not enough memory to store the tii file<br>
2.	we have over then 100000 number of index,if all is opend ,that will weast lots of file descriptor,the file system will not allow.<br>
Build index on Hdfs<br>
1.	We modifyed lucene 3.5 code at 2013.so that we can build index direct on hdfs.(lucene has support hdfs since 4.0)<br>
2.	All the offline data is build by mapreduce on hdfs.<br>
3.	we move all the realtime index from local disk to hdfs <br>
4.	we can ignore disk failure because of index on hdfs<br>
5.	we can move process from on machine to another machine on hdfs<br>
6.	we can quick recover index when a disk failure happend .<br>
7.	we does need recover data when a machine is broker(the Index is so big move need lots of hours),the process can quick move to other machine by zookeeper heartbeat.<br>
8.	all we know index on hdfs is slower then local file system,but why ? local file system the OS make so many optimization, use lots cache to speed up random access. so we also need a optimization on hdfs.that is why some body often said that hdfs index is so slow the reason is that you didn`t optimize it .<br>
9.	we split the hdfs file into fix length block,1kb per block.and then use a lru cache to cache it ,the tii file and some frequent terms will speed up.<br>
10.	some hdfs file does`t need to close Immediately we make a lru cache to cache it ,to reduce the frequent of open file.<br>
Improve solr, so that one core can dynamic process multy index.<br>
Original:<br>
1.	a solr core(one process) only process 1~N index by solr config<br>
Our improve:<br>
2.	use a partion like oracle or hadoop hive.not build only one big index,instand build lots of index by day(month,year,or other partion)<br>
3.	dynamic create table for dynamic businiss<br>
Solve the problem:<br>
1.	to solve the index is to big over then Interger.maxvalue, docid overflow<br>
2.	some times the searcher not need to search all of the data ,may be only need recent 3 days.<br>
Label mark technology for doc values<br>
Original:<br>
1.	group by,sort,sum,max,min ,avg those stats method need to read Original from tis file<br>
2.	FieldCacheImpl load all the term values into memory for solr fieldValueCache,Even if i only stat one record .<br>
3.	first time search is quite slowly because of to build the fieldValueCache and load all the term values into memory<br>
Our improve:<br>
1.	General situation,the data has a lot of repeat value,for exampe the sex file ,the age field .<br>
2.	if we store the original value ,that will weast a lot of storage.<br>
so we make a small modify at TermInfosWriter, Additional add a new filed called termNumber.<br>
make a unique term sort by term through TermInfosWriter, and then gave each term a unique  Number from begin to end  (mutch like solr UnInvertedField). <br>
3.	we use termNum(we called label) instead of Term.we store termNum(label) into a file called doctotm. the doctotm file is order by docid,lable is store by fixed length. the file could be read by random read(like fdx it store by fixed length),the file doesn`t need load all into memory.<br>
4.	the label`s order is the same with terms order .so if we do some calculation like order by or group by only read the label. we don`t need to read the original value.<br>
5.	some field like sex field ,only have 2 different values.so we only use 2 bits(not 2 bytes) to store the label, it will save a lot of Disk io.<br>
6.	when we finish all of the calculation, we translate label to Term by a dictionary.<br>
7.	if a lots of rows have the same original value ,the original value we only store once,onley read once.<br>
Solve the problem:<br>
1.	Hermes`s data is quite big we don`t have enough memory to load all Values to memory like lucene FieldCacheImpl or solr UnInvertedField.<br>
2.	on realtime mode ,data is change Frequent , The cache is invalidated Frequent by append or update. build FieldCacheImpl will take a lot of times and io;<br>
3.	the Original value is lucene Term. it is a string type.  whene sortring or grouping ,thed string value need a lot of memory and need lot of cpu time to calculate hashcode \compare \equals ,But label is number  is fast.<br>
4.	the label is number ,it`s type mabbe short ,or maybe byte ,or may be integer whitch depending on the max number of the label.<br>
5.	read the original value will need lot of io, need iterate tis file.even though we just need to read only docunent.<br>
6.	Solve take a lot of time when first build FieldCacheImpl.<br>
<br>
two-phase search<br>
Original:<br>
1.	group by order by use original value,the real value may be is a string type,may be more larger ,the real value maybe  need a lot of io  because of to read tis,frq file<br>
2.	compare by string is slowly then compare by integer<br>
Our improve:<br>
1.	we split one search into multy-phase search<br>
2.	the first search we only search the field that use for order by ,group by <br>
3.	the first search we doesn`t need to read the original value(the real value),we only need to read the docid and label(see < Label mark technology for doc values>) for order by group by.<br>
4.	when we finish all the order by and group by ,may be we only need to return Top n records .so we start next to search to get the Top n records original value.<br>
Solve the problem:<br>
1.	reduce io ,read original take a lot of disk io<br>
2.	reduce network io (for merger)<br>
3.	most of the field has repeated value, the repeated only need to read once<br>
the group by filed only need to read the origina once by label whene display to user.<br>
4.	most of the search only need to display on Top n (n<=100) results, so use to phrase search some original value could be skip.<br>
<br>
multy-phase indexing<br>
1.	hermes doesn`t update index one by one,it use batch index<br>
2.	the index area is split into four area ,they are called doclist=>buffer index=>ram index=>diskIndex/hdfsIndex<br>
3.	doclist only store the solrinputdocument for the batch update or append<br>
4.	buffer index is a ramdirectory ,use for merge doclist to index.<br>
5.	ram index is also a ramdirector ,but it is biger then buffer index, it can be search by the user.<br>
6.	disk/hdfs index is Persistence store use for big index<br>
7.	we also use wal called binlog(like mysql binlog) for recover<br>
 <br>
two-phase commit for update<br>
1.	we doesn`t update record once by once like solr(solr is search by term,found the document,delete it,and then append a new one),one by one is slowly.<br>
2.	we need Atomic inc field ,solr that can`t support ,solr only support replace field value.<br>
Atomic inc field need to read the last value first ,and then increace it`s value.<br>
3.	hermes use pre mark delete,batch commit to update a document.<br>
4.	if a document is state is premark ,it also could be search by the user,unil we commit it.<br>
we modify SegmentReader ,split deletedDocs into to 3 part. one part is called deletedDocstmp whitch is for pre mark (pending delete),another one is called deletedDocs_forsearch which is for index search, another is also call deletedDocs <br>
5.	once we want to pending delete a document,we operate deletedDocstmp (a openbitset)to mark one document is pending delete.<br>
and then we append our new value to doclist area(buffer area)<br>
the pending delete means user also could search the old value.<br>
the buffer area means user couldn`t search the new value.<br>
but when we commit it(batch)<br>
the old value is realy droped,and flush all the buffer area to Ram area(ram area can be search)<br>
6.	the pending delete we called visual delete,after commit it we called physics delete<br>
7.	hermes ofthen visula delete a lots of document ,and then commit once ,to improve up the Performance one by one <br>
8.	also we use a lot of cache to speed up the atomic inc field.<br>
<br>
<br>
Term data skew<br>
Original:<br>
1.	lucene use inverted index to store term and doclist.<br>
2.	some filed like sex  has only to value male or female, so male while have 50% of doclist.<br>
3.	solr use filter cache to cache the FQ,FQ is a openbitset which store the doclist.<br>
4.	when the firest time to use FQ(not cached),it will read a lot of doclist to build openbitset ,take a lot of disk io.<br>
5.	most of the time we only need the TOP n doclist,we dosn`t care about the score sort.<br>
<br>
Our improve:<br>
1.	we often combination other fq,to use the skip doclist to skip the docid that not used( we may to seed the query methord called advance)	<br>
2.	we does`n cache the openbitset by FQ ,we cache the frq files block into memeory, to speed up the place often read.<br>
3.	our index is quite big ,if we cache the FQ(openbitset),that will take a lots of memory<br>
4.	we modify the indexSearch  to support real Top N search and ignore the doc score sort<br>
<br>
Solve the problem:<br>
1.	data skew take a lot of disk io to read not necessary doclist.<br>
2.	2000billions index is to big,the FQ cache (filter cache) user openbitset take a lot of memor<br>
3.	most of the search ,only need the top N result ,doesn`t need score sort,we need to speed up the search time<br>
4.	<br>
<br>
Block-Buffer-Cache<br>
	Openbitset,fieldvalueCache need to malloc a big long[] or int[] array. it is ofen seen by lots of cache ,such as UnInvertedField,fieldCacheImpl,filterQueryCache and so on. most of time  much of the elements is zero(empty),<br>
Original:<br>
1.	we create the big array directly,when we doesn`t neet we drop it to JVM GC<br>
Our improve:<br>
1.	we split the big arry into fix length block,witch block is a small array,but fix 1024 length .<br>
2.	if a block `s element is almost empty(element is zero),we use hashmap to instead of array<br>
3.	if a block `s non zero value is empty(length=0),we couldn`t create this block arrry only use a null to instead of array<br>
4.	when the block is not to use ,we collectoion the array to buffer ,next time we reuse it<br>
Solve the problem:<br>
1.	save memory<br>
2.	reduce the jvm Garbage collection take a lot of cpu resource.<br>
weakhashmap,hashmap , synchronized problem<br>
1.	FieldCacheImpl use weakhashmap to manage field value cache,it has memory leak BUG.<br>
2.	sorlInputDocunent use a lot of hashmap,linkhashmap for field,that weast a lot of memory<br>
3.	AttributeSource use weakhashmap to cache class impl,and use a global synchronized reduce performance<br>
4.	AttributeSource is a base class , NumbericField extends AttributeSource,but they create a lot of hashmap,but NumbericField never use it .<br>
5.	all of this ,JVM GC take a lot of burder for the never used hashmap.<br>
<br>
Our improve:<br>
1.	weakhashmap is not high performance ,we use softReferance instead of it <br>
2.	reuse NumbericField avoid create AttributeSource frequent<br>
3.	not use global synchronized<br>
<br>
 when we finish this optimization our process,speed up from 20000/s to 60000/s (1k per document).<br>
<br>
Other GC optimization<br>
1.	reuse byte[] arry in the inputbuffer ,outpuer buffer .<br>
2.	reuse byte[] arry in the RAMfile<br>
3.	remove some finallze method, the not necessary.<br>
4.	use StringHelper.intern to reuse the field name in solrinputdocument<br>
<br>
Directory optimization<br>
1.	index commit doesn`t neet sync all the field<br>
2.	we use a block cache on top of FsDriectory and hdfsDirectory to speed up read sppedn <br>
3.	we close index or index file that not often to used.also we limit the index that allow max open;block cache is manager by LRU<br>
<br>
network optimization<br>
1.	optimization ThreadPool in searchHandle class ,some times does`t need keep alive connection,and increate the timeout time for large Index.<br>
2.	remove jetty ,we write socket by myself ,jetty import data is not high performance<br>
3.	we change the data import form push mode to pull mode with like apache storm.<br>
append mode,optimization<br>
1.	append mode we doesn`t store the field value to fdt file.that will take a lot of io on index merger, but it is doesn`t need.<br>
2.	we store the field data to a single file ,the files format is hadoop sequence file ,we use LZO compress to save io<br>
3.	we make a pointer to point docid to sequencefile<br>
<br>
non tokenizer field optimization<br>
1.	non tokenizer field we doesn`t store the field value to fdt field.<br>
2.	we read the field value from label (see  <<Label mark technology for doc values>>)<br>
3.	most of the field has duplicate value，this can reduce the index file size<br>
<br>
multi level of merger server<br>
1.	solr can only use on shard to act as a merger server .<br>
2.	we use multi level of merger server to merge all shards result<br>
3.	shard on the same mathine have the high priority to merger by the same mathine merger server.<br>
	solr`s merger is like this<br>
 <br>
<br>
	hermes`s merger is like this<br>
 <br>
other optimize<br>
1.	hermes support Sql .<br>
2.	support union Sql from different tables;<br>
3.	support view table<br>
<br>
<br>
<br>
如果将来由我开源,hermes的新名字就是hdb<br>
HDB简介<br>
HDB是什么？<br>
	HDB又名Hadoop DB（hermes2.0），是一个构建在HDFS和YARN上的大型分布式数据库系统。HDB旨在为总量在万亿级别、每天千亿级别增量的数据提供近似实时的数据导入，并提供秒级的即席查询与即席统计服务。<br>
HDB特性<br>
1.	数据库的总容量在万亿规模，总存储规模达TB（已实现）<br>
2.	每天千亿级别的增量数据实时导入，数据延迟为几秒（已实现）<br>
3.	每天200亿次的普通多维查询服务（已实现）<br>
4.	每天百万次的多维统计与排序服务（已实现）<br>
5.	多维即席查询服务，千亿数据毫秒级响应（已实现）<br>
支持任意维度组合过滤。<br>
支持任意维度模糊匹配。<br>
6.	多维即席统计服务，百亿数据秒级响应（已实现）<br>
支持多列分组（group by）。<br>
支持多列统计（sum,max,average,min,count等）。<br>
支持多列TOP N排序（order by）。<br>
7.	支持千万级别数据秒级导出服务（已实现）<br>
导出到hdfs，单独下载<br>
8.	存储容灾（已实现）<br>
数据存储在hdfs上，数据不受单机故障而影响。<br>
进程异常可以快速的迁移恢复，不在需要大量的数据拷贝恢复。<br>
9.	服务进程容灾（尚需开发）<br>
采用YARN进行调度，进程异常可以快速的进行恢复，重新调度。<br>
10.	自动负载均衡，动态扩容（尚需开发）<br>
增删机器，根据一致性hash，进程自动进行任务负载均衡。<br>
热部署，更改配置，扩容不影响服务，7*24小时服务。<br>
11.	业务自定义分区（尚需开发，目前只支持按照时间分区）<br>
业务可以根据自身的业务，量身定制分区方式。<br>
不同的业务可以分别采用不同的分区方式，互不影响。<br>
12.	动态建表，自助接入（尚需开发）<br>
数据表可以根据业务的变化动态创建<br>
数据接入直接调用hdb api即可<br>
13.	与mapreduce互通（尚未实现）<br>
提供inputformat与outputformat，方便的与mapreduce互通<br>
可以自由的跟hive,spark,hbase等进行数据交换<br>
14.	SQL方式检索接口（已实现）<br>
15.	索引粒度可以自动的按照配置的条数，时间，等规则自动拆分（尚未实现）<br>
	HDB的历史<br>
1.	2011年支付宝的海狗诞生-支持了支付宝的黄金策多维分析业务<br>
2.	2012年海狗的分支更名为mdrill，开源并支持阿里妈妈的adhoc业务<br>
3.	2012年海狗的分支更名为hermes，支撑腾讯多个多维分析的业务<br>
4.	2014年mdrill与hermes双剑合并，组成新的hermes开拓实时导入服务<br>
5.	2015年对hermes进行重构，更注重高可用7*24小时服务-HDB版本<br>
HDB的商业价值<br>
1.	常规搜索应用<br>
2.	网站流量多维统计（指数统计）<br>
	传统网站的流量指标是经过预处理计算得来，数据维度和粒度固定，不够精细化和个性化<br>
	HDB存储的数据的原始值，通过模糊匹配和统计，可以实现任意维度的指数统计，参考类似应用案例<br>
	百度指数 http://index.baidu.com/<br>
	淘宝指数 http://shu.taobao.com/<br>
3.	用户画像, 人群筛选，自主营销<br>
	一个用户往往会有成百上千个维度，不同的分析师和用户关注的群体是不一样的<br>
1)	卖家往往会关注都是什么样的用户购买自己的商品，生成一张用户画像，并根据用户画像到人群系统中去匹配，还有那些用户跟这些用户比较相近，更容易成交，导出这些用户对齐进行定向的广告<br>
2)	IT运维工程师可能更关注我们的用户在个个省份的分布情况如何，需要在那些省份多布置一些服务器，那些省份的人比较少，应该适当减少一些资源。<br>
类似应用案例<br>
阿里妈妈dmp http://www.alimama.com/news_detail.htm?contentId=646<br>
阿里妈妈dmp精准营销 http://i.wshang.com/Post/Default/Index/pid/35305.html<br>
阿里妈妈是怎么去用阿里数据的 http://wx.52114.org/dianzishangwu/56/279227.html<br>
腾讯使用hermes进行用户画像分析 http://data.qq.com/article?id=817<br>
4.	交易日志查询,短信检索,上网记录查询,病毒库匹配<br>
1)	根据手机号，用户ID，用户昵称等信息快速定位用户的交易记录，处理用户的投诉<br>
2)	移动运营商可以快速对含有某些关键字的短信进行监控<br>
3)	在云扫描系统里，可以快速的对海量的病毒特征进行匹配，识别病毒。<br>
<br>
5.	监控<br>
1)	广告投放监控<br>
	几乎每个网站上都会多多少少有广告，广告效果如何，转化率如何 很多人都会关注这些<br>
	通过HDB可以实时的关注这些广告位的效果，转化率，人群等，可以配置成一种长期的观测与监控机制，如果进行某一种广告推广的效果不慎理想，或者效果特佳，可以实时的变更推广策略，撤销推广或者加大投入。<br>
2)	负载监控<br>
		通过<br>
相关资料<br>
mdrill开源主页https://github.com/alibaba/mdrill<br>
早期的海狗 http://storage.it168.com/a2011/1203/1283/000001283153.shtml<br>
hermes资料 http://data.qq.com/article?id=1312<br>
hermes资料 http://data.qq.com/article?id=1315<br>
<br>
<br>
<br>
