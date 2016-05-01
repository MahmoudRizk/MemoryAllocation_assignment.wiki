Welcome to the MemoryAllocation_assignment wiki!

**Done until now:**



1)  Creating holes table where we define the address in memory of this hole and information about it(
    base_address, size, final_address).
   
    
   PUBLIC FUNCTION:

   **Allocate():** 
   "Where a new entry is entered into the table then the table is automatically sorted and decide if it can 
    merge with the next node if it's a contiguous hole, if not it won't merge"

   **Deallocate()**
   "Reserve a part from a hole(empty space) for the process or take the entire hole space.it will assign a new value
    for the base_address and update the hole size, if the hole size became zero, the table will automatically delete
    delete this entry" 

2) Creating Processes table where we define the address of the process in memory.
   
   PUBLIC FUNCTIONS:
 
  
   **Allocate():**
   "Push_back() into the list the new process"
   
   **Deallocate():**
   "Search for the process by address and the delete it"
