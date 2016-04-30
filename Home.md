Welcome to the MemoryAllocation_assignment wiki!

Done until now:
1) Creating holes table where we define the address in memory of this hole and information about it(
   base_address, size, final_address)
   public functions:
***

   **Allocate():** 
   "Where a new entry is entered into the table then the table is automatically sorted and decide if it can 
    merge with the next node if it's a contiguous hole, if not it won't merge"

   **Deallocate()**
   "Reserve a part from a hole(empty space) for the process or take the entire hole space, if the hole size became 
    zero, the table will automatically delete this entry"

2) Creating Processes table where we define the address of the process in memory.
   