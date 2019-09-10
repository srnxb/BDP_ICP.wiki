
**Problem Statement**

To perform matrix multiplication using mapreduce algorithm.

**Configurations**

-Virtual Box

-Cloudera vm

**Programming elements**

-Hadoop MapReduce

-HDFS

-Eclipse IDE

**Code**

package matrixmultiplication;

import org.apache.hadoop.conf.*;

import org.apache.hadoop.io.LongWritable;

import org.apache.hadoop.io.Text;

import org.apache.hadoop.mapreduce.Mapper;

import org.apache.hadoop.mapreduce.Reducer;

import java.io.IOException;

import java.util.HashMap;

import org.apache.hadoop.fs.Path;

import org.apache.hadoop.mapreduce.*;

import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;

import org.apache.hadoop.mapreduce.lib.input.TextInputFormat;

import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

import org.apache.hadoop.mapreduce.lib.output.TextOutputFormat;

public class matrixmultiplication{

    public static class Map

            extends Mapper<LongWritable, Text, Text, Text> {

        @Override

        public void map(LongWritable key, Text value, Context context)

                throws IOException, InterruptedException {

            Configuration conf = context.getConfiguration();

            int m = Integer.parseInt(conf.get("m"));

            int p = Integer.parseInt(conf.get("p"));

            String line = value.toString();

            // (M, i, j, Mij);

            String[] indicesAndValue = line.split(",");

            Text outputKey = new Text();

            Text outputValue = new Text();

            if (indicesAndValue[0].equals("M")) {

                for (int k = 0; k < p; k++) {

                    outputKey.set(indicesAndValue[1] + "," + k);

                    // outputKey.set(i,k);

                    outputValue.set(indicesAndValue[0] + "," + indicesAndValue[2]

                            + "," + indicesAndValue[3]);

                    // outputValue.set(M,j,Mij);

                    context.write(outputKey, outputValue);

                }
            } 
             else {
                
                // (N, j, k, Njk);

                for (int i = 0; i < m; i++) {

                    outputKey.set(i + "," + indicesAndValue[2]);

                    outputValue.set("N," + indicesAndValue[1] + ","

                            + indicesAndValue[3]);

                    context.write(outputKey, outputValue);

                }

            }

        }

    }

    public static class Reduce

            extends Reducer<Text, Text, Text, Text> {

        @Override

        public void reduce(Text key, Iterable<Text> values, Context context)

                throws IOException, InterruptedException {

            String[] value;

            //key=(i,k),

            //Values = [(M/N,j,V/W),..]

            HashMap<Integer, Float> hashA = new HashMap<Integer, Float>();

            HashMap<Integer, Float> hashB = new HashMap<Integer, Float>();

            for (Text val : values) {

                value = val.toString().split(",");

                if (value[0].equals("M")) {

                    hashA.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));

                } else {

                    hashB.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));

                }

            }

            int n = Integer.parseInt(context.getConfiguration().get("n"));

            float result = 0.0f;

            float m_ij;

            float n_jk;

            for (int j = 0; j < n; j++) {

                m_ij = hashA.containsKey(j) ? hashA.get(j) : 0.0f;

                n_jk = hashB.containsKey(j) ? hashB.get(j) : 0.0f;

                result += m_ij * n_jk;

            }
            if (result != 0.0f) {

                context.write(null,

                        new Text(key.toString() + "," + Float.toString(result)));

            }

        }

    }

    public static void main(String[] args) throws Exception {

        if (args.length != 2) {

            System.err.println("Usage: MatrixMultiply <in_dir> <out_dir>");

            System.exit(2);

        }

        Configuration conf = new Configuration();

        // M is an m-by-n matrix; N is an n-by-p matrix.

        conf.set("m", "1000");

        conf.set("n", "100");

        conf.set("p", "1000");

        @SuppressWarnings("deprecation")

        Job job = new Job(conf, "MatrixMultiply");

        job.setJarByClass(matrixmultiplication.class);

        job.setOutputKeyClass(Text.class);

        job.setOutputValueClass(Text.class);

        job.setMapperClass(Map.class);

        job.setReducerClass(Reduce.class);

        job.setInputFormatClass(TextInputFormat.class);

        job.setOutputFormatClass(TextOutputFormat.class);

        FileInputFormat.addInputPath(job, new Path(args[0]));

        FileOutputFormat.setOutputPath(job, new Path(args[1]));

        job.waitForCompletion(true);

    }

}

 **Problem Explanation and Solution**

Two matrices of the order M*N and N*P are multiplied and a matrix of order M*P is obtained. The Mapper takes the input that is matrix M and N and converts them into key value pairs. The Reducer takes these key value pairs as input and sorts them into two different lists of M and N and matrix multiplication is performed and the sum of the values is taken which gives the resultant matrix.

  **Procedure**

1. The code is copied on to the eclipse IDE by creating a Java Project.
2. The external libraries are added 
3. The jar file is exported from the eclipse IDE.
4. Two input files are created with two different matrices and Hadoop commands are executed 
5. The Resultant matrix is obtained.

    **Output**

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP3/Documentation/Icp3screenshot1.PNG)

![](https://github.com/srnxb/BDP_ICP/blob/master/ICP3/Documentation/icp3screenshot2.PNG)


![](https://github.com/srnxb/BDP_ICP/blob/master/ICP3/Documentation/icp3screenshot3.PNG)

    
  **Limitations**

The process is complicated in eclipse and easier in the other IDEs. Takes time if there are errors.

     
  **References:**

http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html

https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/

http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html

https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/






 
