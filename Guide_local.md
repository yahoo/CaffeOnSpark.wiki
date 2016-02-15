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
${SPARK_HOME}/sbin/start-slave.sh <master-spark-URL>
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

Adjust data/lenet_memory_train_test.prototxt to refer local lmdb files:

```
source: "file://../examples/mnist_train_lmdb/"
source: "file://../examples/mnist_test_lmdb/"
```

Adjust data/lenet_memory_solver.prototxt to use CPU mode.
```
solver_mode: CPU
```

9) Train a DNN network using CaffeOnSpark

```
pushd ${CAFFE_ON_SPARK}/data
rm -rf mnist_lenet.model
spark-submit \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
    ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -train \
        -conf lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:mnist_lenet.model
ls mnist_lenet.model
popd
```

10) Use the trained model to extract features

```
pushd ${CAFFE_ON_SPARK}/data
rm -rf lenet_accuracy_result
spark-submit \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -test \
        -conf lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:mnist_lenet.model \
        -output file:lenet_accuracy_result
cat lenet_accuracy_result
popd
```

11) Use the trained model to extract features

```
pushd ${CAFFE_ON_SPARK}/data
rm -rf lenet_features_result
spark-submit \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -features ip2 \
        -label label \
        -conf lenet_memory_solver.prototxt \
        -devices 1 \
        -model file:mnist_lenet.model \
        -output file:lenet_features_result
cat lenet_features_result*
popd
```









