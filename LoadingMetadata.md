# Loading expVIP metadata #


##Loading factors ##
The first thing to do is to setup the available factors. The factor file looks like:

```
factor	order	name	short
Age	1	7 days	7d
Age	2	seedling stage	see
Age	3	14 days	14d
Age	4	three leaf stage	3_lea
Age	5	24 days	24d
Age	6	tillering stage	till
Age	7	fifth leaf stage	5_lea
Age	8	1 cm spike	1_sp
Age	9	two nodes detectable	2_no
Age	10	flag leaf stage	f_lea
Age	11	anthesis	anth
Age	12	2 dpa	2dpa
Age	13	4 dpa	4dpa
High level age	1	seedling	see
High level age	2	vegetative	veg
High level age	3	reproductive	repr
High level stress/disease	1	none	none
High level stress/disease	2	disease	dis
High level stress/disease	3	abiotic	abio
High level stress/disease	4	transgenic	trans
High level tissue	1	spike	spike
High level tissue	2	grain	grain

```

1. Double click in  ```load_factors.sh``` in the desktop
![alt text](images/LoadFactors01.png "")
1. When  prompted, run execute in terminal 
![alt text](images/LoadFactors02.png "")
1. By default, the script goes to ```/media```, which is the folder containing the ```shared folders``` that wehere setup in the [LoadingVM](LoadingVM) step 
![alt text](images/LoadFactors03.png "")

