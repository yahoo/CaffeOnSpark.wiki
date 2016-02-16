# Running CaffeOnSpark on EC2 

1) Setup EC2 key pair

Please follow [AWS instruction](http://docs.aws.amazon.com/cli/latest/userguide/cli-ec2-keypairs.html) to create a keyapir. Here is an example command:

```
export EC2_KEY=ec2_${USER}
export EC2_PEM_FILE=~/.ssh/ec2_${USER}.pem
ec2-create-keypair -O ${AWS_ACCESS_KEY_ID} -W ${AWS_SECRET_ACCESS_KEY} --region eu-west-1 ${EC2_KEY}
emacs ${EC2_PEM_FILE}
chmod 600 ${EC2_PEM_FILE}
```

The above command will create a private key file (PEM) that is accessible by you only.

2) Launch a Spark cluster with 2 slaves on g2.2xlarge  nodes with an CaffeOnImage AMI.

This spot request may take a while for AWS to fullfil. Please check at [AWS EC2 console](https://eu-west-1.console.aws.amazon.com/ec2/v2/home)


```
export AMI_IMAGE=ami-01c67472
echo '#cloud-config
disable_root: false
runcmd:
  - source /root/.bashrc
  - export HADOOP_HOME=/root/ephemeral-hdfs
  - export SPARK_HOME=/root/spark
  - export PATH=${PATH}:${HADOOP_HOME}/bin:${SPARK_HOME}/bin
  - export CAFFE_ON_SPARK=/root/CaffeOnSpark
  - sudo ln /dev/null /dev/raw1394' > /tmp/cloud-config.txt
${SPARK_HOME}/ec2/spark-ec2 --key-pair=${EC2_KEY} --identity-file=${EC2_PEM_FILE} \
			    --region=eu-west-1 --zone=eu-west-1c \
			    --ebs-vol-size=50 \
			    --instance-type=g2.2xlarge \
			    --master-instance-type=m4.xlarge \
			    --ami=${AMI_IMAGE}  -s 2 \
			    --spot-price 1.0 \
			    --copy-aws-credentials \
			    --hadoop-major-version=yarn --spark-version 1.6.0 \
			    --no-ganglia \
			    --user-data /tmp/cloud-config.txt \
			    launch caffeonspark
``` 

You will have a Spark master and 2 slaves launched at EC2 with ebaove script.


3) ssh onto Spark master

```
# ex. export MASTER_HOST=ec2-52-49-119-101.eu-west-1.compute.amazonaws.com
export MASTER_HOST=<SPARK_MASTER_HOST>
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -i ${EC2_PEM_FILE} root@${MASTER_HOST}
```

4) Install mnist dataset

```
source ~/.bashrc
export HADOOP_HOME=/root/ephemeral-hdfs
export SPARK_HOME=/root/spark
export PATH=${PATH}:${HADOOP_HOME}/bin:${SPARK_HOME}/bin
export CAFFE_ON_SPARK=/root/CaffeOnSpark
pushd ${CAFFE_ON_SPARK}/caffe-public/
wget https://raw.githubusercontent.com/BVLC/caffe/master/data/mnist/get_mnist.sh
chmod +x get_mnist.sh
./get_mnist.sh
mv *-idx*-ubyte data/mnist/
examples/mnist/create_mnist.sh
#mv examples/mnist/*_lmdb ../data
hadoop fs -mkdir /mnist_train_lmdb
hadoop fs -mkdir /mnist_test_lmdb
hadoop fs -put examples/mnist/mnist_train_lmdb/data.mdb /mnist_train_lmdb/
hadoop fs -put examples/mnist/mnist_test_lmdb/data.mdb /mnist_test_lmdb/
popd
```

5) Train a DNN network using CaffeOnSpark

```
pushd ${CAFFE_ON_SPARK}/data
export MASTER_URL=spark://$(hostname):7077
hadoop fs -rm -f /mnist_lenet*
spark-submit --master ${MASTER_URL} \
    --files lenet_memory_train_test.prototxt,lenet_memory_solver.prototxt \
    --num-executors 2  \
    --conf spark.driver.extraLibraryPath="${LD_LIBRARY_PATH}" \
    --conf spark.executorEnv.LD_LIBRARY_PATH="${LD_LIBRARY_PATH}" \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
    ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -train \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
	-connection ethernet \
        -model /mnist_lenet.model
hadoop fs -ls /mnist_lenet*
popd
```

5) Test the DNN model to verify its accuracy

```
pushd ${CAFFE_ON_SPARK}/data
hadoop fs -rm -f /lenet_accuracy_result
spark-submit --master ${MASTER_URL} \
    --files lenet_memory_train_test.prototxt,lenet_memory_solver.prototxt \
    --num-executors 2  \
    --conf spark.driver.extraLibraryPath="${LD_LIBRARY_PATH}" \
    --conf spark.executorEnv.LD_LIBRARY_PATH="${LD_LIBRARY_PATH}" \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -test \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
        -model /mnist_lenet.model \
        -output /lenet_accuracy_result
hadoop fs -cat /lenet_accuracy_result*
popd
```

5) Use the trained model to extract features

```
pushd ${CAFFE_ON_SPARK}
hadoop fs -rm -f /lenet_accuracy_result
spark-submit --master ${MASTER_URL} \
    --files lenet_memory_train_test.prototxt,lenet_memory_solver.prototxt \
    --num-executors 2  \
    --conf spark.driver.extraLibraryPath="${LD_LIBRARY_PATH}" \
    --conf spark.executorEnv.LD_LIBRARY_PATH="${LD_LIBRARY_PATH}" \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -features accuracy,loss \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
        -model /mnist_lenet.model \
        -output /lenet_features_result
hadoop fs -cat /lenet_features_result*
popd
```

6) Destroy EC2 clusters

```
${SPARK_HOME}/ec2/spark-ec2 --key-pair=${EC2_KEY} --identity-file=${EC2_PEM_FILE} \
			    --region=eu-west-1 --zone=eu-west-1c \
			    destroy caffeonspark
```

