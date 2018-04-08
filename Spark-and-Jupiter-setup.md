# Setup Jupiter and spark environment
version: python 2.7
spark : spark-2.0.0

### step 1: Install Jupyter Notebook
           $pip install jupyter

### step 2 :  Install Scala
          $sudo apt-get install scala
          $scala -version 

### step 3 : Download Apache Spark
https://spark.apache.org/downloads.html
After downloading file unzip the file locally
          
$tar -zxvf spark-2.0.0-bin-hadoop2.7

### step 4 : Configure Spark and Jupyter environment variables
vi ~/.bashrc

PATH="$HOME/bin:$HOME/.local/bin:$PATH"

export SPARK_HOME='/home/yogesh/spark/spark-2.0.0-bin-hadoop2.7'

export PATH=$SPARK_HOME:$PATH

export PYTHONPATH=$SPARK_HOME/python:$PYTHONPATH

export PYSPARK_DRIVER_PYTHON="jupyter"

export PYSPARK_DRIVER_PYTHON_OPTS="notebook"


export PYSPARK_PYTHON=python2.7

### step 5 : sudo chmod 777 spark-2.0.0-bin-hadoop2.7
        pip install findspark

### step 6 :launch jupyter notebok
          $jupyter notebok

add these code in jupyter notbook
import findspark
findspark.init('/home/yogesh/spark/spark-2.0.0-bin-hadoop2.7')
import pyspark


http://jmedium.com/pyspark-in-python/