# Let's try out Google Cloud Platform (GCP)

## Why do I need Google Cloud ?

My slave nodes have quite typical hardware(HW) specifications; 16 vCores with 64 GB memory. Most of mid-size data calculations are quite well done using my 4 nodes spark/hadoop cluster, along with an interactive env using Jupyter Notebook. 


==
You can be eye-shopping around cloud mall(?)s and find out which HWs are quite fit for your calculations. 
Though AWS is quite good, I have found that GCP provides better HW configurations:  
[Google Cloud Node HW Specifications](https://cloud.google.com/compute/docs/machine-types)

## Basic Steps to utilize Dataproc in Google Cloud Platforms 

Since I can fully test pyspark codes using my standalone/Jupyter notebook combo, I only use GCP for submitting my pyspark scripts. 


1. Make a GCP account 

Yeh, free $300 balance in your billing account! 

2. Create a "project" and link your billing to this new project 

3. Create a "cluster" instance in the `dataproc` option. 

You need to check the "version" of "image" to properly select the compatible pyspark (at least, if there are some lib version issues).
If you like to use a Jupyter notebook on GCP, there is an option launching with the notebook. 
 
4. There are two (three?) ways to use your new cluster. 

4.1 `ssh` to the master node and run the pyspark code on it 

4.2 use command-line SDKs such as `gcloud` `gsutil` on your local terminal. I prefer this to the above. 

Here is a basic example to run THE PI program:

` gcloud dataproc jobs submit pyspark --cluster spark-mini --region asia-northeast1 ./pi.py `


## Walk-through for Pyspark-ing Multiverses in GCP

1. Creating an instance 

I need a large dataproc cluster with enabling the package of spark/graphframes. 

The basic quota is too small, 24 cores with 256 GB? 
I have to make a query for increasing my quota to 192 cores with 2048 GB. 

For enabling spark/graphframes, I have to 

2. Installing basic softwares 

3. Running pyspark codes 