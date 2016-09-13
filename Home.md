12-Sep-2016
Michael McCormick

# Technical Task


## (1-2) Postcode validataion

Results from running Performance engineering task.

Unsorted counts:

failed count = 19,365

succeeded count = 2,128,489

total count = 2,147,854


Sample of invalid postcodes:

row_id    postcode      Manual check using Royal Mail Postcode checker  

1133851   111 111       no postcode match  
1364144   PL15 PPP      no postcode match  
1585315   Xx            no postcode match  
1679192   SO1 0AA       no postcode match  
1711494   SO5 4PH       shows 2 matches but then shows S11AA  
211589    BR98 3XG      no postcode match  
755983    77PXY 9JF     no postcode match  

The majority of  the invalid postcodes have the same Area and District such which have belonged (after checking on the web) belong to a defunct large user such as SO9 7YT.

Also, the regular expression provided to validate postcodes was implemented as part of unit testing (Junit) and were found to match the expected results that were given.


## (3) Performance engineering  

Creating the failed unsorted datasets wasn’t a problem as they could be done with just one read and write operation performing only one scan - without affecting the resources of the computer/Out of Memory.

However, sorting the unsorted datasets was an issue as the larger dataset of valid postcodes was 2,128,489 and having done a test which did a complete read scan of this dataset, took about a minute for my computer to do. Therefore, if I was to implement a solution that would have to scan the entire dataset each time to compare values would take.
2,128,489 / 60 min = 35,474.82 hours / 24 hours = 1,478.117 days / 364.25 = 4.06 years

I considered using a linked list/merge-sort and implementing short-circuit evaluations, however this would still take a long time to run. 

I also considered using a SQL database engine (PostgreSQL/MySQL etc) to help with the sort but decided to implement the solution using only Java code as I believed it had the functionality to process the data with a bit of creative programming.

I used the larger of the datasets (succeeded_validation.csv) to test against my solution, which was to use a combination disk and memory, taking into account my computer system having, 2.00 GB RAM, 32-bit OS, x64-based processor. 

I output feedback to the console, with timestamps at various stages of the process. This allowed me to measure any bottlenecks/problems.

I created two sort processes, one using mainly Disk I/O access and the other Memory only.

The memory only process for sorting the records failed for the 2,128,489 row_id’s, however it worked for the smaller dataset of failed_validation.csv of 19,365, therefore I kept the process as part of my solution.

The memory sort process times for the smaller file of 9,365 were:
Start:	<13-Sep-16 01:02:15>
End:	<13-Sep-16 01:02:17>
Therefore this part of the process only took 2 secs.

The Disk IO/memory sort process times for the larger file of 2,128,489 were:
Start time - <13-Sep-16 01:01:50>
End time:	<13-Sep-16 01:02:15>
Therefore part of the process only took 25 secs.


The overall time for loading the import_data.csv and sort/creating the final failed/succeeded sorted validation files were:

Overall Time
============
start time: Tue Sep 13 13:00:58 BST 2016
end   time: Tue Sep 13 13:03:12 BST 2016

Therefore the overall time to complete the task(2)  was 2 mins 14 sec’s.

The code could be improved further especially from a developers point of view, I ran out of time towards the end as I was concentrating on completing the Task outputs.

I would consider what I have created at this point to be a first draft of a working solution.












