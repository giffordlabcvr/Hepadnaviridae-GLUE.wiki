### 1\. The GLUE Engine and Command Layer

* * * * *

GLUE contains an interactive **command layer** that serves as its public interface, enabling users (and client programs) to manipulate data in GLUE projects. The command layer provides a range of productivity-oriented features such as automatic command completion, command history and interactive paging through tabular data. 

Projects within GLUE are structured according to an underlying [data model](https://github.com/giffordlabcvr/Hepadnavirus-GLUE/wiki/Core-Schema), and users interact with data objects using a command-line interface (the GLUE console).

The GLUE console operates based on the mode path, which reflects the current position within the data model. Depending on your position in the data model, different commands become available.

For example, in the root mode path (i.e. `Mode path: /`), the list command is available for listing projects.

```
Mode path: /
GLUE> list project 
+==============+=========================================+
|     name     |              description                |
+==============+=========================================+
| hepadnaviridae | A GLUE project for the Hepadnaviridae |
+==============+=========================================+
Projects found: 1

```


### 2\. Navigation

* * * * *

You can navigate into a specific data object, such as the hepadnaviridae project, via the GLUE console. For example, if you type the following command and press return, the mode path will update as shown:

```
Mode path: /
GLUE> project hepadnaviridae
OK
Mode path: /project/hepadnaviridae
```

Under this mode path, tab command completion reveals new options for the list command, reflecting the data model.

```
GLUE> list 
alignment           almt-member         custom-table-row    feature             
feature-location    format              member-floc-note    module              
reference           sequence            source              var-almt-note       
variation  
```

We can also navigate into alignment objects, as shown here:

```
Mode path: /project/hepadnaviridae
GLUE> alignment AL_GENUS_Avihepadnavirus
OK
Mode path: /project/hepadnaviridae/alignment/AL_GENUS_Avihepadnavirus
```

This will make new command options available - as revealed by tab command completion:

```
Mode path: /project/hepadnaviridae/alignment/AL_GENUS_Avihepadnavirus
GLUE> 
add                amino-acid         clear              commit             config             
console            count              data-util          demote             derive             
descendent-tree    exit               export             extract            file-util          
glue-engine        help               list               member             new-context        
project-mode       quit               remove             render-object      root-mode          
run                score              set                show               unset              
variation          web-list           
```


-   **Exiting a Level:** To move up one level in the data model:

```
GLUE> exit
```

You will return to the previous level:

```
Mode path: /project/hepadnaviridae
```

-   **Shortcut to Project or Root Levels:** To return directly to the project or root level:

```
GLUE> project-mode
Mode path: /project/hepadnaviridae/

GLUE> root-mode
Mode path: /
```


### 3\. Executing Commands

* * * * *

The command line interface provides a means to interact with project data items. For example, alignments can be listed using the following command:

```
Mode path: /
GLUE> project hepadnaviridae list alignment -s parent.displayName name clade_category parent.displayName
+==============================+================+=======================+
|             name             | clade_category |  parent.displayName   |
+==============================+================+=======================+
| AL_GENUS_Avihepadnavirus     | Genus          | Family Hepadnaviridae |
| AL_GENUS_Herpetohepadnavirus | Genus          | Family Hepadnaviridae |
| AL_GENUS_Metahepadnavirus    | Genus          | Family Hepadnaviridae |
| AL_GENUS_Orthohepadnavirus   | Genus          | Family Hepadnaviridae |
| AL_GENUS_Parahepadnavirus    | Genus          | Family Hepadnaviridae |
+==============================+================+=======================+
Alignments found: 5
```

### Command Breakdown

-   **Command**: `project hepadnaviridae list alignment -s parent.displayName name clade_category parent.displayName`

    -   **project hepadnaviridae**: Sets the active project to 'hepadnaviridae', meaning all subsequent commands apply to this project.
    -   **list alignment**: Lists all alignments defined in the project.
    -   **-s parent.displayName**: Sorts the output by the `parent.displayName` field, which represents the display name of the parent alignment.
    -   **name clade_category parent.displayName**: Specifies the fields to display in the output:
        -   `name`: The name of each alignment.
        -   `clade_category`: The taxonomic category (e.g., Subfamily, Genus, Supergenus) assigned to the alignment.
        -   `parent.displayName`: The display name of the parent alignment, which provides hierarchical context.

### Output Breakdown

-   **Table Headers**:

    -   `name`: The unique identifier of the alignment.
    -   `clade_category`: Indicates the taxonomic rank of the alignment (e.g., Subfamily, Genus).
    -   `parent.displayName`: Shows the name of the parent alignment that categorizes the current alignment.
-   **Sorting**:

    -   The output is sorted by the `parent.displayName` field. This means that alignments are grouped and listed in order based on their parent alignments' display names.
-   **Output Rows**:

    -   Each row represents an alignment within the 'hepadnaviridae' project.
    -   The rows are grouped by their parent alignment, and within each group, the specific alignments are listed along with their clade category.


### 4\. GLUE Modules

* * * * *

A significant amount of functionality in the command layer is provided via the "**module**" mechanism. The current release of the GLUE engine includes more than [40 module types](http://glue-tools.cvr.gla.ac.uk/#/moduleReference), all documented online. When a module is created, the associated commands for that module type become available.

Modules are stored as data objects, each containing a configuration document that modulates the operation of its commands. This flexibility allows module functionality to be customized for each project. For example, module commands can:

-   Work with or update the project dataset.
-   Operate on data obtained from the local file system or attached to incoming web requests.
-   Interface with external bioinformatics programs such as BLAST+.

Modules help adapt built-in functionality on a per-project basis, facilitating a wide range of operations.


* * * * *