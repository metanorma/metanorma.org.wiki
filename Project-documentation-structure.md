## Types of content
Following the Diataxis method, the docs content is divided into these four content types:

<table>
  <tr>
   <td>
   </td>
   <td><a href="https://diataxis.fr/tutorials/#tutorials">Tutorials</a>
   </td>
   <td><a href="https://diataxis.fr/how-to-guides/#how-to">How-to guides</a>
   </td>
   <td><a href="https://diataxis.fr/reference/#reference">Reference</a>
   </td>
   <td><a href="https://diataxis.fr/explanation/#explanation">Explanation</a>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>introduce, educate, lead
   </td>
   <td>guide, demonstrate
   </td>
   <td>states, describes, informs
   </td>
   <td>explains, clarifies, discusses
   </td>
  </tr>
  <tr>
   <td>answers the question
   </td>
   <td>“Can you teach me to…?”
   </td>
   <td>“How do I…?”
   </td>
   <td>“What is…?”
   </td>
   <td>“Why…?”
   </td>
  </tr>
  <tr>
   <td>oriented to
   </td>
   <td>learning
   </td>
   <td>tasks
   </td>
   <td>information
   </td>
   <td>understanding
   </td>
  </tr>
  <tr>
   <td>purpose
   </td>
   <td>to allow the newcomer to get started
   </td>
   <td>to show how to solve a specific problem
   </td>
   <td>to describe the machinery
   </td>
   <td>to explain
   </td>
  </tr>
  <tr>
   <td>form
   </td>
   <td>a lesson
   </td>
   <td>a series of steps
   </td>
   <td>dry description
   </td>
   <td>discursive explanation
   </td>
  </tr>
  <tr>
   <td>analogy
   </td>
   <td>teaching a child how to cook
   </td>
   <td>a recipe in a cookery book
   </td>
   <td>a reference encyclopaedia article
   </td>
   <td>an article on culinary social history
   </td>
  </tr>
</table>

## Editing Content

The content types tutorials, how-to guides, and explanation are edited in AsciiDoc. However, AsciiDoc makes it hard to reuse content efficiently, so it might make sense to switch to DITA or another structured writing approach in the future. 

Since reference documentation needs to adhere to a strict structure, it is edited in YAML. Using a Ruby script, the YAML file gets compiled into the desired output. This allows for more flexible reuse, since AsciiDoc and Liquid only provide cumbersome mechanisms for reuse.  

For further information on editing content, have a look at the [[Style Guide]].

## Content structure: Where to store content?

Due to the different requirements in terms of versioning and target audience, the docs are stored in two places:

* Tutorials, how-to guides, and explanation are stored in the [Metanorma.org repository](https://github.com/metanorma/metanorma.org). These types of topics should be created by a technical writer.
* The reference docs are stored in the respective flavor repository for the following reasons:
    * Authoring workflow: The developer that makes changes to the flavor needs to update the reference document before releasing a new version. This also leads to version-specific documentation and makes it easier to distinguish which version supports which features. 
    * Forking: If someone forks a flavor repository, they have the reference documentation on their local machine. This simplifies looking things up & ensures offline-access. 


## Related links
* [[Flavor repository link list]]
* Documentation [[Style Guide]]
* Documentation [[Templates]]



