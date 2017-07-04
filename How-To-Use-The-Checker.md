* Install Java correctly.
* Clone this repository.
* Note that the common folder and the checker always have to be in the same parent folder. Check a single model as follows:
	
         cd models
         java -jar "../checker/checker.jar" -f "django/DBSchema.megal"

* Check a folder:

         cd models
         java -jar "../checker/checker.jar" -f "django"
         
* Check all models: 
	
         cd models
         java -jar ../checker/checker.jar
         
* When you are offline, you should turn off warnings that are created because you aren't connected to the internet via '-nocon'

         cd models
         java -jar ../checker/checker.jar -f django/DBSchema.megal -nocon