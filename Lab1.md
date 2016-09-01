Scala Program to count the number of sentences in a given file. The structure follows as:
Firstly, as an input pass on a file containing a few sentences in it.This is taken as RDD[string] in two partitions. A Map operation is performed on the file which results out in a key, value pairs  and then followed by a reduce operation where key being the sentence and value being the repetition of the sentence. This output file is taken as a input file to sorted them out.

**Screenshots:** Included as a link



