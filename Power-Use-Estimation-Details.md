Comparing the following two commits:

1. 1ef47cf7dc7c5399639abfa1fd2be9714de71233

2. 70afc9813534799b4fc9ace0424fccc14ef3f940

While the two commits are far from each other, the more recent one is full app with locations, tags, receipts, and elastic search implemented. The previous commit, had all the features excluding the above (tags was completed except for the filtering feature). Below I will try to detail possible reasons for several of the major system call changes. The code changes associated with the system calls were all unable to locate the associated code, again this is likely due to how far the commits are from each other; however, I will try to detail some of the significant changes below. 

**fcntl64** Moderately significant change with more file operations than the previous version. Due to saving receipt photos in the newer version. This would change file operations as before it was just saving basic claim data to sharedpreferences but the images would be saved to the device as well. 

**lseek** Probably using more file/memory operations than the previous version. This is likely due to the same reason as described above with receipt photos. More memory operations is also due to the claims and expenses having more data then before (locations). 

**mprotect** Using more memory operations than the previous version. This is again, likely due to more information being stored in the claims. When there is more information stored in the claims, the mappers have to do more memory operations to store the data associated with each of the claims. 

**open** Opening more often than the previous version. This is likely due to having online functionality and receipts. When we pull data from the online server we need to map the data into the app which would open more than before. Before, receipts weren't even included so the fact that they are included now would increase the number of open operations.