This is the available helpers (non-exhaustive list):
* time_entries_by_group: 
    * Role: return the rounded sum of time entries for a selected group and a selected project
    * Parameters:
        * project: the selected project
        * group: the selected group
        * begin_date: the begin period date
        * end_date: the end period date
* time_entries_by_group: 
    * Role: return the rounded sum of time entries for a selected project
    * Parameters:
        * project: the selected project
        * begin_date: the begin period date
        * end_date: the end period date
* round: 
    * Role: return the rounded value of a number
    * Parameters:
        * value : the selected value 
        * digit: the number of digit wanted (default 2)
* issues_count_per_month: 
    * Role: return the number of issues created i, a selected month in an issues list
    * Parameters:
        * issues: the selected issues
        * month: the selected month
