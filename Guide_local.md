# Install and Execute CaffeOnSpark Locally

1)  Clone the CaffeOnSpark repo

```
export CAFFE_ON_SPARK=/home/${USER}/CaffeOnSpark
pushd ${CAFFE_ON_SPARK}/..
git clone https://github.com/yahoo/CaffeOnSpark.git --recursive
pushd CaffeOnSpark/caffe-public/
cp Makefile.config.example Makefile.config
popd
```

2) Adjust CaffeOnSpark/caffe-public/Makefile.config as needed

```
CPU_ONLY := 1  #if you havce CPU
USE_CUDNN := 1 #if you want to use CUDNN
```

3) Install caffe prerequists per http://caffe.berkeleyvision.org/installation.html

4) Build CaffeOnSpark

```
pushd CaffeOnSpark
make build
popd
jar -xvf caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar META-INF/native/linux64/liblmdbjni.so
mv META-INF/native/linux64/liblmdbjni.so ${CAFFE_ON_SPARK}/caffe-distri/distribute/lib
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${CAFFE_ON_SPARK}/caffe-public/distribute/lib:${CAFFE_ON_SPARK}/caffe-distri/distribute/lib
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/cuda-7.0/lib64
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/mkl/lib/intel64/
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/home/y/lib64:/home/y/lib64/mkl/intel64
```

5) Installl Apache Hadoop 2.6 per http://hadoop.apache.org/releases.html

```
wget http://apache.arvixe.com/hadoop/common/hadoop-2.6.4/hadoop-2.6.4.tar.gz
gunzip hadoop-2.6.4.tar.gz 
tar -xvf hadoop-2.6.4.tar 
export HADOOP_HOME=/home/${USER}/hadoop-2.6.4
export PATH=${HADOOP_HOME}/bin:${HADOOP_HOME}/sbin:${PATH}
```

6) Install Apache Spark 1.6.0 per instruction at http://spark.apache.org/downloads.html

```
wget http://apache.arvixe.com/spark/spark-1.6.0/spark-1.6.0-bin-hadoop2.6.tgz
gunzip spark-1.6.0-bin-hadoop2.6.tgz 
tar -xvf spark-1.6.0-bin-hadoop2.6.tar 
export SPARK_HOME=/home/${USER}/spark-1.6.0-bin-hadoop2.6
export PATH=${SPARK_HOME}/bin:${PATH}
```

7) Launch Spark cluster per http://spark.apache.org/docs/latest/spark-standalone.html

Start master:
```
${SPARK_HOME}/sbin/start-master.sh
```
Here is an example of Spark log for the above command, which contains a Spark master URL
```
16/02/14 23:12:56 INFO Master: Registered signal handlers for [TERM, HUP, INT]
16/02/14 23:12:56 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
16/02/14 23:12:57 INFO SecurityManager: Changing view acls to: afeng
16/02/14 23:12:57 INFO SecurityManager: Changing modify acls to: afeng
16/02/14 23:12:57 INFO SecurityManager: SecurityManager: authentication disabled; ui acls disabled; users with view permissions: Set(afeng); users with modify permissions: Set(afeng)
16/02/14 23:12:57 INFO Utils: Successfully started service 'sparkMaster' on port 7077.
16/02/14 23:12:57 INFO Master: Starting Spark master at spark://losewhose.corp.ne1.yahoo.com:7077
16/02/14 23:12:57 INFO Master: Running Spark version 1.6.0
16/02/14 23:12:57 INFO Utils: Successfully started service 'MasterUI' on port 8080.
16/02/14 23:12:57 INFO MasterWebUI: Started MasterWebUI at http://10.90.132.60:8080
16/02/14 23:12:57 INFO Utils: Successfully started service on port 6066.
16/02/14 23:12:57 INFO StandaloneRestServer: Started REST server for submitting applications on port 6066
16/02/14 23:12:58 INFO Master: I have been elected leader! New state: ALIVE
```

Strt one or more workers and connect them to the master via master-spark-URL (ex. spark://losewhose.corp.ne1.yahoo.com:7077).
```
export MASTER_URL=<master-spark-URL>
${SPARK_HOME}/sbin/start-slave.sh ${MASTER_URL}
```

Go to MasterWebUI, you should see workers alaunched with this master.


8) Install mnist dataset

```
pushd ${CAFFE_ON_SPARK}/caffe-public
wget https://raw.githubusercontent.com/BVLC/caffe/master/data/mnist/get_mnist.sh
chmod +x get_mnist.sh
./get_mnist.sh
examples/mnist/create_mnist.sh
popd
```

Adjust data/lenet_memory_train_test.prototxt to use absolute paths, such as.

```
source: "file:///home/afeng/CaffeOnSpark/examples/mnist_train_lmdb/"
source: "file://home/afeng/CaffeOnSpark/examples/mnist_test_lmdb/"
```

Adjust data/lenet_memory_solver.prototxt to use CPU mode and absolte path for net prototxt.
```
net: /home/afeng/CaffeOnSpark/data/lenet_memory_train_test.prototxt
solver_mode: CPU
```

9) Train a DNN network using CaffeOnSpark

```
rm -rf mnist_lenet.model
spark-submit --master ${MASTER_URL} \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
    ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -train \
        -conf ${CAFFE_ON_SPARK}/data/lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:${CAFFE_ON_SPARK}/mnist_lenet.model
ls -l mnist_lenet.model
```

Please check the Spark Worker Web UI to see the progress of training. 

```
I0215 04:45:41.444522 26306 solver.cpp:237] Iteration 0, loss = 2.45106
I0215 04:45:41.444772 26306 solver.cpp:253]     Train net output #0: loss = 2.45106 (* 1 = 2.45106 loss)
I0215 04:45:41.444911 26306 sgd_solver.cpp:106] Iteration 0, lr = 0.01
I0215 04:46:10.320430 26306 solver.cpp:237] Iteration 100, loss = 0.337411
I0215 04:46:10.320597 26306 solver.cpp:253]     Train net output #0: loss = 0.337411 (* 1 = 0.337411 loss)
I0215 04:46:10.320667 26306 sgd_solver.cpp:106] Iteration 100, lr = 0.00992565
I0215 04:46:37.602695 26306 solver.cpp:237] Iteration 200, loss = 0.2749
I0215 04:46:37.602886 26306 solver.cpp:253]     Train net output #0: loss = 0.2749 (* 1 = 0.2749 loss)
I0215 04:46:37.602932 26306 sgd_solver.cpp:106] Iteration 200, lr = 0.00985258
I0215 04:46:59.177289 26306 solver.cpp:237] Iteration 300, loss = 0.165734
I0215 04:46:59.177484 26306 solver.cpp:253]     Train net output #0: loss = 0.165734 (* 1 = 0.165734 loss)
I0215 04:46:59.177533 26306 sgd_solver.cpp:106] Iteration 300, lr = 0.00978075
I0215 04:47:27.075026 26306 solver.cpp:237] Iteration 400, loss = 0.26131
I0215 04:47:27.075108 26306 solver.cpp:253]     Train net output #0: loss = 0.26131 (* 1 = 0.26131 loss)
I0215 04:47:27.075125 26306 sgd_solver.cpp:106] Iteration 400, lr = 0.00971013
```

10) Test the accuracy of trained model 

```
rm -rf lenet_accuracy_result
spark-submit --master ${MASTER_URL} \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -test \
        -conf ${CAFFE_ON_SPARK}/data/lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:${CAFFE_ON_SPARK}/mnist_lenet.model \
        -output file:${CAFFE_ON_SPARK}/lenet_accuracy_result
cat lenet_accuracy_result
```

11) Use the trained model to extract features

```
rm -rf lenet_features_result
spark-submit --master ${MASTER_URL} \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -features accuracy,loss \
        -conf ${CAFFE_ON_SPARK}/data/lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:${CAFFE_ON_SPARK}/mnist_lenet.model \
        -output file:${CAFFE_ON_SPARK}/lenet_features_result
cat lenet_features_result/*
```

The output will be several part files containing info such as:

```
{"SampleID":"00000457","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000458","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000459","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000460","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000461","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00005000","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000462","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00005001","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000463","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00000464","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00005002","accuracy":[1.0],"loss":[0.014952901]}
{"SampleID":"00005003","accuracy":[1.0],"loss":[0.014952901]}
```


12) Shutdown Spark cluster 


```
${SPARK_HOME}/sbin/stop-slave.sh
${SPARK_HOME}/sbin/stop-master.sh
```



