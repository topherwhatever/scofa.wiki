The object info_list is passed along functions in the package to facilitate execution. Eventually, the object can then be saved to a .RDS file for efficient long-term storage. These files, if standardized, could be collected into a database for use in the future. 

* `info_list` is an R list object (this could be translated to a Python dictionary). Some of its current contents include: 
* `info_list[['exam_code']]` - The simple local exam code. If these these codes are uniform, they can be used as an exam identifier.
* `info_list[["nitms_form"]]` - Number of items on the exam.
* `info_list[["nitms"]]` - Number of items on the analyzed exam. In pooled exams, nitms >= nitms_form.
* `info_list[["noptions"]]` - the number of multiple choice options, eg. 4 
* `info_list[["codes"]]` - Option codes to be used to write control card, eg., "CODES = ABCD-"
* `info_list[["Items_pool"]]` - dataframe with columns ENTRY and ID

This list is ongoing and malleable. The list is to be pared down to only data that we'd like to archive for easy access.