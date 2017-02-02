# lab assignment 2 

## Introduction to Spark 

a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

## Transformations Used 

**filter(func)**
Purpose: new RDD by selecting those data elements on which func returns true

**map(func)**
Purpose: return new RDD by applying func on each data element

**flatMap(func)**
Purpose: Similar to map but func returns a Seq instead of a value. For example, mapping a sentence into a Seq of words

## Actions used  

**intersection()**
Purpose: new RDD containing all elements from source RDD and argument

**count()**
Purpose: Get the number of data elements in the RDD

**take (n)**
Purpose: fetch first n data elements in an RDD. Computed by driver program. 

**foreach (func)**
Purpose: execute function for each data element in RDD. Usually used to update an accumulator(discussed later) or interacting with external systems.

**saveAsTextFile(path)**
Purpose: Writes the content of RDD to a text file or a set of text files to local file system/ HDFS

## case in map reduce paradigm

![](https://github.com/pru12345/Bigdata-Spring-2017/blob/master/lab%201/documentation/Capture123.PNG) 

**Code:**

import org.apache.spark.{SparkContext, SparkConf}

  object SparkWordCount {

    def main(args: Array[String]) {

      System.setProperty("hadoop.home.dir","C:Users/dhema/Downloads/winutils.exe");
      val sparkConf = new SparkConf().setAppName("SparkWordCount").setMaster("local[*]")
      val sc = new SparkContext(sparkConf)

      val input = sc.textFile("input").flatMap(line => {line.split(" ")})
      val input1 = sc.textFile("input1").flatMap(line => {line.split(" ")})
      println("input text file is divided into strings ")
      input.foreach(println)
      val a= input.map(x=>(x,x.length.toDouble))//make a key value pair of (word , length of word)
      val asize=a.count()
      a.saveAsTextFile("output1")
      val b= input1.map(x=>(x,x.length.toDouble))
      val bsize=b.count()
      println( "input.txt contain " + asize + "words , input1.txt contain " + bsize + "words ")

      val a_3=a.filter{case (x, y) => y == 3}//three letter Words

      val a1=a.sortBy(_._2,false).take(5)//top 5 words in length
      val unique_words  = input.intersection(input1)
      unique_words.foreach(println)
      unique_words.saveAsTextFile("output")
      val unique_word_count = unique_words.count()
      println("total common words "+ unique_word_count)
     }

  }

**Output:** 

input text file is divided into strings 

input.txt contain 143 words , input1.txt contain 77 words 

total common words 50


 