**(You should read "Knowledge Levels" and "Model Structure" first as it's fundamental for the workflow.)**

## Ingredients for Recovery

Select a reusable technology that you want to analyze. From here on two types of resources are important. 
* Derive technology knowledge from official documentation, e.g., books or official web documents. 
* Systematically analyze technology (API) usage in one to many applications. 

## Documentation-based megamodelling

Megamodelling only based on documentation and no showcase is tough as most of the information is hidden between lines. To retrieve a megamodel from documentation only, a large amount of experience is necessary and the model may not be accurate. Thoughts are common like "Okay, if A exists, then I know that B should also exist in analogy to that other technology that I know, which basically realizes similar things". 

* You still need showcases for **accuracy**.
* Identify documentation with high quality (e.g. books and well maintained official documents).
* At best, you can find tutorials that explain the technology along a showcase. This basically results in the same kind of process as suggested in "Code-based megamodelling". 
* Information on an ontological classification can be found at the beginning.
* The text structure hints at aspects. Most aspects are mentioned as section titles.
* You should download the documentation as .pdf format and annotate your pdf(s) files. 
  * Use highlighting and use colors for different types of entities (e.g., blue for artifacts, yellow for concepts, green for languages, etc.).
  * Make sure for functions and artifacts that you can differentiate between entities that you include in your megamodel and those that you do not include.


## Code-based megamodelling
Analyze how a technology is used in code.

* Search for an application that uses the technology. At best, the application is a showcase. So, either the technology's documentation refers to it or the app is maintained in projects such as 101 [contributions](https://101wiki.softlang.org/search?q=&namespace%5Bname%5D=Contribution). 

* Systematically identify different aspects of technology usage. For example, when using ANTLR different aspects come into play (see Model Structure). For any technology such aspects can be identified and should be explained in **separate .megal files**. Thus, a **separation of concerns** is emphasized.

* At last, make sure that every aspect that you megamodel can be identified in any application that reuses the technology for this aspect. Thus, **reproducibility** is emphasized.

## Tips

* Always start with creating a simple .megal file. 
* Use the checker from the start. It should help you in your progress as it suggests you what kind of information is still missing.
* Additionally, you may use the visualizer to explore your megamodel.
* Any term that is used to denote a certain kind artifact (e.g., listener, model, instance model, etc.) should be introduced as a Role as soon as you find a section or some article defining this term. 
* Introducing subsets of languages only makes sense, if there exists a function whose domain or range is exactly the subset and not the more generic language.