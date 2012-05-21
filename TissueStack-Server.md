
This program is made to run on the server side of the TissueStack project.

This program is made to be flexible and open to new functionality. To achieve this, a plugin system has been implemented in order to ease the development of future functionality.

# Usage:
## I. In the Shell

`TissueStack [file.mnc]`

## II. In the internal prompt command

`load <plugin name> [PATH]`

`start <plugin name> [options …]`

`unload <plugin name>`

# Plugins:
## I) Introduction
The plugin system loads shared libraries (*.so) on the fly. Call the "init" function of the plugin and after that start it. Each plugin is executed in a separate thread.
 	
## II) Technical details

### I) Introduction
The core of the system provides 3 (for the moment) native functions to interact with plugins: load | start | unload.
All these functions are callable through the command prompt integrated in the core.

### II) Structures

All the following structures are provided to share information between the core and the plugin, some of them contain internal core variables that have been omitted from the following documentation.
In order to have access to all the information needed the core system provides these structures:
* t_plugin

This structure contains all the basic information about the plugin

    int             error; // variable that contains general errors
    int             busy; // variable initialized to 0, if this variable is set to 1 the plugin can't be started again until this variable is set again to 0.
    char            *name; // the name of the plugin entered on the load function.
    char            *path; // path of the shared library
    void            *handle; // pointer on the symbol table of the plugin
    void            *stock; // variable initially set to NULL, which can be used to stock internal information of the plugin.
    t_plugin        *next; // pointer on the next plugin of the chained list.

- t_args_plug:

This structure is received on the init|start|unload function of the plugin it contains some general information:

    char            **commands; // Array of strings. Each string is an argument entered on the prompt when the start function is called.
    char            *name; // name of the plugin
    char            *path; // path of the plugin
    t_plugin        *this; // pointer to a plugin structure which represents the current plugin 
    t_tissue_stack  *general_info; // pointer to the general structure of the core


- t_tissue_stack:

This structure is the main structure of the core, it contains all the core information:

    t_vol          *volume; // pointer to the volume structure
    t_plugin       *first; // pointer to the first plugin of the chained list
    t_thread_pool  *tp; // pointer to the threadpool structure


- t_vol:

This structure contains all the volume information:

    mihandle_t     minc_volume; // variable initialised by the MINC library
    int            dim_nb; // number of volume’s dimensions
    midimhandle_t  *dimensions; // array of dimensions of the volume
    unsigned int   *size; // array of int which each box contains the size of the relative dimension
    char           *path; // path of the MINC file
    unsigned int   slices_max; //  number of slices presents on the bigger dimension

- t_thread_pool:

This structure contains all the informations relative to the thread pool.

    pthread_mutex_t lock; // mutex associated to all the threads presents to the thread pool. it can be used to protect some portions of code
    int            nb_workers; // number of threads
    int            tasks_to_do; // number of task to perform
    void           (*add)(void *(*function)(void *), void *args, t_thread_pool *p); // function pointer on the “add task” function in the thread pool. This pointer can be used by a plugin to add tasks on the thread pool.

## III) How to build a plugin

### I) Requirements

All the plugins must provide the following functions:

`void 	*init(void *args)`
		
`void 	*start(void *args)`

`void 	*unload(void *args)`

### II) Example


### III) Compilation

To compile a plugin, create object files (*.o) with gcc flags "-c", these files also need to be compiled with the flag -fPIC (essential for shared libraries)

e.g. `gcc -c *.c -fPIC`

Secondly the object files need to be compiled normally with an additional flag; -shared. This creates a shared library used by the program.

e.g. `gcc -o name.so -shared *.o`

# System Requirements:

## I) Os’s

For the moment the program and its plugins can run only on a Linux system
	
## II) Libraries dependency

The program use the following libraries:
- libpng (http://www.libpng.org/)
- libpthread (natively present on Linux Systems)
- libdl (natively present on Linux Systems)
- MINC library (http://www.bic.mni.mcgill.ca/ServicesSoftware/MINC)

# Known Bugs: