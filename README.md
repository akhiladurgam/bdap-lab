# bdap-lab

Here are 15 HDFS operations in the same format:

Step 1: Create a Directory in HDFS
hdfs dfs -mkdir /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -mkdir /user/cloudera/myDir

Step 2: List Files in HDFS
hdfs dfs -ls /user/cloudera

Output:
[cloudera@localhost ~]$ hdfs dfs -ls /user/cloudera
Found 1 items
drwxr-xr-x   - cloudera supergroup          0 2023-02-20 14:30 /user/cloudera/myDir

Step 3: Create a File and Put it into HDFS
echo "Hello, World!" > myFile.txt
hdfs dfs -put myFile.txt /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -put myFile.txt /user/cloudera/myDir

Step 4: List Files in HDFS Directory
hdfs dfs -ls /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -ls /user/cloudera/myDir
Found 1 items
-rw-r--r--   1 cloudera supergroup         14 2023-02-20 14:30 /user/cloudera/myDir/myFile.txt

Step 5: Display File Contents
hdfs dfs -cat /user/cloudera/myDir/myFile.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -cat /user/cloudera/myDir/myFile.txt
Hello, World!

Step 6: Copy File in HDFS
hdfs dfs -cp /user/cloudera/myDir/myFile.txt /user/cloudera/myDir/myFile_copy.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -cp /user/cloudera/myDir/myFile.txt /user/cloudera/myDir/myFile_copy.txt

Step 7: List Files in HDFS Directory
hdfs dfs -ls /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -ls /user/cloudera/myDir
Found 2 items
-rw-r--r--   1 cloudera supergroup         14 2023-02-20 14:30 /user/cloudera/myDir/myFile.txt
-rw-r--r--   1 cloudera supergroup         14 2023-02-20 14:30 /user/cloudera/myDir/myFile_copy.txt

Step 8: Move File in HDFS
hdfs dfs -mv /user/cloudera/myDir/myFile_copy.txt /user/cloudera/myDir/myFile_moved.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -mv /user/cloudera/myDir/myFile_copy.txt /user/cloudera/myDir/myFile_moved.txt

Step 9: List Files in HDFS Directory
hdfs dfs -ls /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -ls /user/cloudera/myDir
Found 2 items
-rw-r--r--   1 cloudera supergroup         14 2023-02-20 14:30 /user/cloudera/myDir/myFile.txt
-rw-r--r--   1 cloudera supergroup         14 2023-02-20 14:30 /user/cloudera/myDir/myFile_moved.txt

Step 10: Get File from HDFS
hdfs dfs -get /user/cloudera/myDir/myFile.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -get /user/cloudera/myDir/myFile.txt

Step 11: Merge Files in HDFS
hdfs dfs -cat /user/cloudera/myDir/myFile.txt /user/cloudera/myDir/myFile_moved.txt > mergedFile.txt
hdfs dfs -put mergedFile.txt /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -put mergedFile.txt /user/cloudera/myDir

Step 12: Display Merged File Contents
hdfs dfs -cat /user/cloudera/myDir/mergedFile.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -cat /user/cloudera/myDir/mergedFile.txt
Hello, World!
Hello, World!

Step 13: Change Replication Factor
hdfs dfs -setrep -w 2 /user/cloudera/myDir/myFile.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -setrep -w 2 /user/cloudera/myDir/myFile.txt
Replication 2 set: /user/cloudera/myDir/myFile.txt

Step 14: Remove Files from HDFS
hdfs dfs -rm /user/cloudera/myDir/myFile.txt
hdfs dfs -rm /user/cloudera/myDir/myFile_moved.txt
hdfs dfs -rm /user/cloudera/myDir/mergedFile.txt

Output:
[cloudera@localhost ~]$ hdfs dfs -rm /user/cloudera/myDir/myFile.txt
Deleted /user/cloudera/myDir/myFile.txt
[cloudera@localhost ~]$ hdfs dfs -rm /user/cloudera/myDir/myFile_moved.txt
Deleted /user/cloudera/myDir/myFile_moved.txt
[cloudera@localhost ~]$ hdfs dfs -rm /user/cloudera/myDir/mergedFile.txt
Deleted /user/cloudera/myDir/mergedFile.txt

Step 15: Remove Directory from HDFS
hdfs dfs -rm -r /user/cloudera/myDir

Output:
[cloudera@localhost ~]$ hdfs dfs -rm -r /user/cloudera/myDir
Deleted /user/cloudera/myDir

That's it! You've executed 15 HDFS operations.
