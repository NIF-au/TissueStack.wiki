This program is made to run on the server side of the TissueStack project.

This program is made to be flexible and open to new functionality. To achieve this, a plugin system has been implemented in order to ease the development of future functionality.

# Usage:
## I. In the Shell

`TissueStack [file.mnc]`

## II. In the internal prompt command

`load <plugin name> [PATH]`

Load (by calling the function `init()` contained in the plugin) and attribute a name to a plugin. The `PATH` indicate the path associate to a shared library (*.so).

`start <plugin name> [options …]`

Start the plugin (designed by the name chosen in the `load`command). The plugin is started by calling the function `start()` contained in it. This command can be followed by arguments unique to each plugin.

`unload <plugin name>`

Unload the plugin (designed by the name chosen in the `load`command). The plugin is unloaded by calling the function `unload` contained in it. This command free the memory associated to the plugin.

`list <volumes | plugins> [--verbose]`

List all the volumes or plugins loaded inside of the server. The `--verbose`option can be added in order to get further information.

`file <load | unload> [file.mnc]`

Load or unload a volume linked to a MINC file.


# Plugins:
## I) Introduction
The plugin system loads shared libraries (*.so) on the fly. Call the `init()` function of the plugin and after that start it. Each plugin is executed in a separate thread.

## II) Existent plugins

### PNG Extractor

#### Description

The PNG Extractor plugin extract data from the minc file in order to generate images files (*.png) of a slice, a portion of a slice or multiple slices.
Is possible also to enlarge, minimise or lower the resolution (in order to have light files) of the image(s) generated.

/!\ Work only in 3 dimensions

#### Arguments and configuration

The following arguments are mandatory when the plugin is started through the prompt of the TissueStack Server.
- The 1st(string) argument is the path of the MINC file in order to identify the volume.
- The 2nd(int) and 3rd(int) arguments are respectively the first slice and the last slice to extract in the 1st dimension of the volume, meaning all the slices within this range will be extracted. These two arguments can be equal to -1 to not consider the dimension. If the 3rd argument is equal to zero, all the slices, starting from the one indicated by the 2nd parameter until the last one of this dimension, will be extracted. 
- The 4th(int) and 5th(int) arguments are respectively the first slice and the last slice to extract in the 2nd dimension of the volume, meaning all the slices within this range will be extracted. These two arguments can be equal to -1 to not consider the dimension. If the 5th argument is equal to zero, all the slices, starting from the one indicated by the 4th parameter until the last one of this dimension, will be extracted.
- The 6th(int) and 7th(int) arguments are respectively the first slice and the last slice to extract in the 3nd dimension of the volume, meaning all the slices within this range will be extracted. These two arguments can be equal to -1 to not consider the dimension. If the 7th argument is equal to zero, all the slices, starting from the one indicated by the 6th parameter until the last one of this dimension, will be extracted.
- The 8th(float) argument is a scale factor used to enlarge or minimise the image(s) generated. When this argument is 1 the image(s) generated is not scaled, under 1 the image is minimised and upper 1 the image(s) is enlarged.
- The 9th(int) argument is a lower resolution factor used to minimise the quality and weight of the image(s)
- The 10th(int) argument is the size in pixel of the the square cropped of the image(s). This argument can be -1 to invalidate this options and get the entire image(s).
- The 11th(int) argument is the starting `Y` row (starting from the upper left corner) of the cropping area.
- The 12th(int) argument is the starting `X` point of each row. 

_Example:_

The following command line mean, that all the slices of all the dimensions will be extracted in the original size and original resolution of the data stored in the volume.

`start <PNG Extractor name> /volume/path/file.mnc 0 0 0 0 0 0 1 1 -1 0 0`

The following command line mean, that the 80th slice of the 1st dimension will be extracted in half size and original resolution of the data stored in the volume.

`start <PNG Extractor name> /volume/path/file.mnc 80 81 -1 -1 -1 -1 0.5 1 -1 0 0`

The following command line mean, that a portion of 256x256 pixel starting from the point 100,200 of the slices between the 120th slice and the 132th of the 1st dimension will be extracted in the double of the size and half of the resolution of the data stored in the volume.

`start <PNG Extractor name> /volume/path/file.mnc -1 -1 120 132 -1 -1 2 2 256 100 200`

>N.B.:
If the start method is called by another plugin through the functions `(*plug_actions)(t_tissue_stack *general, char *command_line, void *box)` (contained int the t_tissue_stack structure) is possible to put a FILE * to the last argument, in this case all the images will be written in this FILE.


## III) Technical details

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

## IV) How to build a plugin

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