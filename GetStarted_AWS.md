# Get Started CaffeOnSpark on EC2 

1) Setup EC2 key pair

Please follow (AWS instruction)[http://docs.aws.amazon.com/cli/latest/userguide/cli-ec2-keypairs.html] to create a keyapir. Here is an example command:

```
export EC2_KEY=ec2_${USER}
export EC2_PEM_FILE=~/.ssh/ec2_${USER}.pem
ec2-create-keypair -O ${AWS_ACCESS_KEY_ID} -W ${AWS_SECRET_ACCESS_KEY} --region eu-west-1 ${EC2_KEY}
emacs ${EC2_PEM_FILE}
chmod 600 ${EC2_PEM_FILE}
```

The above command will create a private key file (PEM) that is accessible by you only.

2) Launch a Spark cluster with an CaffeOnImage AMI.

```
export AMI_IMAGE=ami-9cd968ef
${SPARK_HOME}/ec2/spark-ec2 --key-pair=${EC2_KEY} --identity-file=${EC2_PEM_FILE} --region=eu-west-1 --zone=eu-west-1c --ebs-vol-size=50 --instance-type=g2.2xlarge --ami=${AMI_IMAGE}  -s 2 --copy-aws-credentials --hadoop-major-version=yarn --spark-version 1.6.0 --spot-price 1.5 --no-ganglia launch caffeonspark
``` 

3) ssh onto Spark master

```
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -i ${EC2_PEM_FILE} root@<MASTER> /Users/afeng/.ssh/andy_eu.pem root@<MASTER>
```

4) Install mnist dataset

```
pushd ${CAFFE_ON_SPARK}/caffe-public
wget https://raw.githubusercontent.com/BVLC/caffe/master/data/mnist/get_mnist.sh
chmod +x get_mnist.sh
./get_mnist.sh
examples/mnist/create_mnist.sh
hadoop fs -put examples/mnist/mnist_train_lmdb hdfs:///projects/machine_learning/image_dataset/
hadoop fs -put examples/mnist/mnist_test_lmdb hdfs:///projects/machine_learning/image_dataset/
popd
```

5) Train a DNN network using CaffeOnSpark

```
pushd ${CAFFE_ON_SPARK}/data
hadoop fs -rm hdfs:///mnist_lenet*
spark-submit \
    --files lenet_memory_train_test.prototxt,lenet_memory_solver.prototxt \
    --num-executors 1  \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
    ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -train \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
        -model hdfs:///mnist_lenet.model
hadoop fs -ls hdfs:///mnist_lenet*
popd
```

5) Test the DNN model to verify its accuracy

```
pushd ${CAFFE_ON_SPARK}
hadoop fs -rm hdfs:///lenet_accuracy_result
spark-submit \
    --files data/lenet_memory_train_test.prototxt,data/lenet_memory_solver.prototxt \
    --num-executors 1  \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -test \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
        -model hdfs:///mnist_lenet.model \
        -output hdfs:///lenet_accuracy_result
hadoop fs -cat hdfs:///lenet_accuracy_result*
popd
```

5) Use the trained model to extract features

```
pushd ${CAFFE_ON_SPARK}
hadoop fs -rm hdfs:///lenet_accuracy_result
spark-submit \
    --files data/lenet_memory_train_test.prototxt,data/lenet_memory_solver.prototxt \
    --num-executors 1  \
    --class com.yahoo.ml.caffe.CaffeOnSpark  \
      ${CAFFE_ON_SPARK}/caffe-grid/target/caffe-grid-0.1-SNAPSHOT-jar-with-dependencies.jar \
        -features ip2 \
        -label label \
        -conf lenet_memory_solver.prototxt \
        -devices 2 \
        -model hdfs:///mnist_lenet.model \
        -output hdfs:///lenet_features_result
hadoop fs -cat hdfs:///lenet_features_result*
popd
```

