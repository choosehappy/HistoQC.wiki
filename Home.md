# 1. Philosophy

HistoQC consists of a pipeline of modules sequentially applied to an image. These modules act on the image to (a) produce metrics, and (b) produce output images after applying thresholds or running classifiers.

When an image is loaded it is initially assigned a &quot;True mask&quot; indicating that every pixel in the image is artifact free and &quot;useful&quot; for analysis. This mask is internally referred to as _img\_mask\_use_.

The HistoQC approach uses the specified pipeline to sequentially refine the _img\_mask\_use_ mask. For example, while initially the entire image is considered useful, after the &quot;    LightDarkModule.getIntensityThresholdPercent:tissue&quot; module is run, the background of the tissue should now be set to false, refining the locations in the image which are suitable for computation and analysis.

As such, the order of the events in the pipeline is important as the regions considered for computation may be affected. In particular, most modules have the option to &quot;limit\_to\_mask&quot; which implies that the module&#39;s operations will only take place in the regions currently identified as accepted by _img\_mask\_use_. For example, when computing image color distributions, one would like to only operate on the part of the image that has tissue and avoid the white background which will artificially inflate the white value of the distribution, thus placing &quot;HistogramModule.getHistogram&quot; after &quot;LightDarkModule.getIntensityThresholdPercent:tissue&quot; is ideal.

# 2.Suggested workflow

Through various experiments, we have come to the following suggested workflow. Depending on your task and the expected homogeneity of your dataset, this approach may be rather extreme, so it is suggested that you modify your approach accordingly.

1. Run HistoQC on all images using a minimal pipeline, such as the one contained in config\_first.ini. This allows for discovery of images which are scanned at different magnifications, e.g., 20x and 40x images. Additionally it performs basic tissue detection (white threshold) and subsequently computes histograms and differences to target templates. Using this information, split the cohort into sub-cohorts based on these values since (a) various modules are likely to function differently at different magnifications, (b) the _image level_ which is loaded by openslide will be different, implying potential memory issues (loading too big of an image accidently) or attempting to open a level which doesn&#39;t exist.

Ideally, one wants to create sub-cohorts which have the same magnifications, contain the same number of internal storage format levels (&quot;levels&quot;), and share similar appearance properties (lightness, stain intensity, etc)

This can be done easily using the web user interface and the parallel coordinates graph. Clicking and dragging on any of the axis allows for the creation of filters which update both the table above and the images below. Dragging an existing filter up and down dynamically adjusts the filters. When looking at a filtered view of the table one can click &quot;Save Filtered&quot; and save just that particular subset of images.

Additionally, if there are images which should be removed, multi-selecting them and clicking &quot;Delete&quot; will remove them from the table. Subsequently clicking save will result in a subset of the output file.

2. Once the sub-cohorts are built, you can rerun the pipeline using an expanded set of models which have higher computational load. An example of the full pipeline is in config.ini, designed to work with H&amp;E images at 40x. Various configuration options are discussed below. Here again, we can identify images which are either not suitable for computation due to artifacts but also we can determine if the suggested masks are appropriate for the desired downstream computational tasks. An easy way of doing this is to click on the &quot;compare&quot; drop down and select &quot;\_fuse.png&quot;, which will show the original image next to the fused images.

In case of errors: For example, if some images caused errors because of out of memory, you can rerun pipeline simply by deleting their output directories. They are easily found because they don&#39;t have thumbnail images (which are created in the last step in all pipelines). Example matlab code to do this:

```
files=dir('*.svs');
for zz=1:length(files)
    fname=files(zz).name;
        if(~exist(sprintf('%s/%s_thumb.png',fname,fname),'file'))
            fprintf('%s\n',fname);
            rmdir(fname,'s');
        end
end
```

# 3. Pipeline configuration

## 3.1.Pipeline module order

The pipeline configuration is specified using a configuration file. A default config.ini is supplied in the repository. The configuration syntax is that of python&#39;s [configparser](https://docs.python.org/3/library/configparser.html). In brief this means that the configuration file has sections, and each section has key value parameters. In the HistoQC setting, the sections are named for their associated module.

There is only a single required section, which is called &quot;[pipeline]&quot;. This section defines, again in sequential order, the steps which will be taken on a per image basis. An example pipeline configuration is presented here:
```
[pipeline]
steps= BasicModule.getBasicStats
    BasicModule.getMag
    ClassificationModule.byExampleWithFeatures:pen_markings
    #ClassificationModule.byExampleWithFeatures:pen_markings_red
    ClassificationModule.byExampleWithFeatures:coverslip_edge
    #LightDarkModule.getIntensityThresholdPercent:bubble
    LightDarkModule.getIntensityThresholdPercent:tissue
    #BubbleRegionByRegion.pixelWise
    LightDarkModule.getIntensityThresholdPercent:darktissue
    MorphologyModule.removeSmallObjects
    MorphologyModule.fillSmallHoles
    BlurDetectionModule.identifyBlurryRegions
    BasicModule.finalProcessingSpur
    BasicModule.finalProcessingArea
    HistogramModule.compareToTemplates
    HistogramModule.getHistogram
    BrightContrastModule.getContrast
    BrightContrastModule.getBrightness
    DeconvolutionModule.seperateStains
    SaveModule.saveFinalMask
    SaveModule.saveThumbnail
    BasicModule.finalComputations
```

We note here that it is possible to use the _same_ module multiple times, with different settings and assign it a different name. For example getIntensityThresholdPercent applies a threshold to the image, and &quot;getIntensityThresholdPercent:tissue&quot; applies a high threshold to remove the background on the slide, while &quot;getIntensityThresholdPercent:darktissue&quot; applies a low threshold to identify regions which may contain artifacts such as folded tissue or drastic overstaining. Each instance of the module is defined as the base module name (getIntensityThresholdPercent) plus a double colon followed by the specific instance name of that module (e.g., &quot;:darktissue&quot;). Later on in the configuration file, we can see the associated sections are named exactly the same ([LightDarkModule.getIntensityThresholdPercent:darktissue]), and that each section contains a &quot;name:&quot; parameter, which is used as the output name of the image as well as the column name in the tsv results file.

## 3.2.Pipeline image size

The BaseImage section&#39;s image\_work\_size parameter specifies the default size of the internal representation of the image to be used in the pipeline. Most modules, unless otherwise specified, will use an image of this size to perform their operation, thus setting a suitable size is important. In most cases, it is infeasible to load an entire 40x whole slide mount, but even having done so would not provide greater specificity in many of the metrics (e.g., color distributions). As such a default of &quot;1.25x&quot; is recommend, which specifies examining the image at a magnification of 1.25x.

There are 4 ways to specify the desired image size


1. When image\_work\_size &lt; 1 and is a floating point number, it is considered a downscaling factor of the original image (e.g., new.image.dimensions = image.dimensions \* image\_work\_size)

2. if image\_work\_size &lt; 100, it is considered to indicate the _level_ of image to load using the openslide pointer. In the case of Aperio Svs, this typically coincides with {0=Base, 1 = 4:1, 2=16:1, 3=32:1, etc}

3. if image\_work\_size &gt; 100, this is considered to be the _exact_ longest dimension desired (e.g., an image of size 1234 x 2344, if image\_work\_size  is set to 500, the output will be 263 x 500). Note this will cause different magnifications per image (if they&#39;re of different sizes)

4. If image\_work\_size = 1.25x, this is considered to be the desired apparent magnification. On one hand, this makes processing a bit easier, as each image, regardless of its base magnification, will be made to have the same apparent magnification but this comes with 2 caveats: (1) the computation time to generate each of these images could be 1 minute or more as the next higher level magnification needs to be loaded and literately down sampled to the desired magnification (in cases of going from 2x to 1.25x this is rather trivial but going from 5x to 1.25x can take a few moments), (2) one should really consider if their downstream analytics are capable of handling heterogeneity (otherwise its best to split images by base magnification and base number of levels). This approach is different than #1, as #1 directly loads the next highest magnification and then resizes it downwards, potentially exploding memory, this approach sequentially loads smaller tiles, resizes them, and then merges them together, drastically reducing memory overhead.

**BEWARE**: these operations are not free! In cases #1 and #3, we leverage the openslide &quot;get\_thumbnail&quot; function to produce the requested image. This function works by taking the _next_ largest image layer, loading it, and then downsizing it to the requested size. One can image that if the image\_work\_size size is not properly set, the whole uncompressed image will be loaded before down sampling and thus likely exploding available resources.

# 4.Adding classification type modules

Most of the modules are implemented using statistics or thresholds and are thus relatively easy to setup. The classification modules represent a departure from that simplicity and are not only the most sophisticated modules in HistoQC, but also the most powerful. The classification approach consists of first loading exemplar images from which to create a model. Each exemplar should consists of 2 images of the same size, the first the original image and the second a binary mask. Each set is specified under the &quot;examples&quot; parameter, one per line, and each separated by a double colon like so:

```
examples: ./pen/1k\_version/pen\_green.png:./pen/1k\_version/pen\_green\_mask.png
          #./pen/1k\_version/pen\_red.png:./pen/1k\_version/pen\_red\_mask.png
```

Which indicates that relative or absolute location of 2 exemplars (pen\_green and pen\_red), and their associated mask (pen\_green\_mask.png and pen\_red\_mask.png). The mask is a binary image (i.e., only containing the values {0,1} identifies which pixels should be used as the positive class in the image (e.g., 1), and the pixels which should be used as the negative class (e.g., 0). It usually makes sense for these images to be of the same magnification specified by &quot;image\_work\_size&quot;, as this will improve the performance of the classifier.

In the second step, after the images are loaded, a classifier is trained. To improve the robustness of the classifier, we allow for the computation of a number of different pixel-features to augment the original RGB space. These features are those implemented in skimage.filters [http://scikit-image.org/docs/dev/api/skimage.filters.html] and include:

```
features:  frangi
           laplace
           rgb
           #lbp
           #gabor
           #median
           #gaussian
```

Each of their parameters can be set by using the feature name as the prefix to the parameter, for example: &quot;frangi\_black\_ridges: True&quot;, sets the &quot;black\_ridges&quot; parameter of the frangi filter to true. A single model is trained and shared by all threads which request access to it reducing memory and training efforts.

After the model is trained, it is retained in memory, and is applied at the appropriate time to the images identified by HistoQC. Internally, the output from this is a probability likelihood that a particular pixel belongs to the trained positive class, but as a real value output is not suitable here, we accept a parameter &quot;tresh&quot; which will apply a threshold to the probability map to provide the final binary value mask which is used in downstream analysis.

# 5.Remotely Viewing

If the analysis and data is performed on a remote server, it is possible to view the results in the UI without downloading a copy of all of the output images locally. This is slightly more complex, but not overly burdensome

1. Download a local copy of the results.tsv file

2. Make sure the HistoQC/UserInterface/Data directory contains a link (or copy) of the directory created by the qc\_pipeline.py

3. Launch a python simple HTTP server (this is a build-in python module), and note the port it is listening on:

HistoQC/UserInterface$ python -m SimpleHTTPServer

Serving HTTP on 0.0.0.0 port 8000 ...

4. Go to [http://ip\_address:8000](http://ip_address:8000), you should be able to see the HistoQC user interface, from there select the result file you downloaded locally.

5. Interact with user interface in the normal fashion

# 6.Extending HistoQC

HistoQC was specifically designed to be very modular and allow for easy extensibility by even novice programmers. For new functionality, it is recommended to look at the available modules, identify one which is most similar in functionality to the new target functionality, and use that as a basis for future development.

Here we will describe the components necessary to have a fully functioning module.

## 6.1.Naming

The filename of the new module should be descriptive of the class of the module. For example, &quot;HistogramModule&quot; consists of functionality associated with histograms. The filename is thus HistogramModule.py. Inside of this file, we can define individual functions, for example &quot;compareToTemplates&quot;, which loads templates and compares their distributions to the image&#39;s distributions. To add the module to the pipeline, we simply need to add a line of the format _filename_._function_ to the [pipeline] section in the &quot;steps&quot; list, and at run time, HistoQC will dynamically load this function into the memory space. In this example, we would add &quot;HistogramModule.compareTemplates&quot; to the list. Note that the &quot;py&quot; extension has been removed from the filename. By adding a section named [HistogramModule.compareTemplates] to the bottom of the configuration file, we can supply parameters which will automatically become available at function execution time.

## 6.2.Internal Representation (default variables)

Looking at the HistogramModule.compareTemplates function mentioned above we can see the function&#39;s prototype has two parameters:

_def compareToTemplates(s, params):_

 _All_ modular functions in the pipeline list receive these two parameters (i.e., s and params), and thus are the keys to communicating and storing information in HistoQC.

### 6.2.1.Params

Params contains the parameters for that specific modular function as specified in the configuration file. Any values added to here will be lost after the function exists. They can be accessed in the function as a standard python dictionary, but using the _get_ method with a reasonable default and appropriate casting is _highly_ suggested:

_thresh = float(params.get(&quot;threshold&quot;, .5))_

In this example, we load the variable &quot;threshold&quot; from the file. If it doesn&#39;t exist, we assume a default value of .5. In both cases we case the result to a float, as the configuration parser may potentially return a string as opposed to the desired type.

### 6.2.2.S

&quot;s&quot; is a hold-all dictionary with 1 instance per image and is of type BaseImage. It contains all of the metrics, metadata, and masks. Most importantly it contains an already opened openslide pointer for usage in loading the slide. There are some default keys and functions provided for your usage which cover most operations. The default keys are discussed here:

| Key | Description |
| --- | --- |
| s[&quot;warnings&quot;] | Append any warnings to this field and they will appear in the tsv file under the &quot;warnings&quot; column. Used for informing the user that things in a particular module may not have gone as expected |
| s[&quot;filename&quot;] | The filename of the image |
| s[&quot;outdir&quot;] | The location of the directory for the particular image, useful for saving masks |
| s[&quot;os\_handle&quot;] | The pre-opened openslide handle. It is possible to use this directly, but for more robust access, one might consider using the _getImgThumb_ described below |
| s[&quot;image\_work\_size&quot;] | Discussed in the above section, specifies the default image working size |
| s[&quot;img\_mask\_use&quot;] | A binary mask indicating where at this stage in the pipeline HistoQC believes the artifact tissue to be |
| s[&quot;comments&quot;] | This is typically left blank so that the front end or downstream user has a dedicated column for their comments already available in the spreadsheet, but regardless may be added to if additional information is warranted |
| s[&quot;completed&quot;] | This keeps an automatically updated list of the modules which have been completed (by name), allowing for the enforcement of prerequisites |

The available functions are discussed here:

| Function | Description |
| --- | --- |
| addToPrintList(name, val) | Providing the name and the value (in string format) will dynamically add this value to the output tsv file, and will also appear in the front end |
| getImgThumb(dim) | As discussed above in Pipeline image size, this will obtain a numpy representation of the underlying image. The additional functionality here also will cache the image locally so that subsequent requests for the image at that size will return immediately as opposed to requiring additional computation time to produce. |

## 6.3.Saving output images

Examining output images is one of the most important features of HistoQC, as a result adding additional output images is easily done. Here we examine a line of code which saves an output image (where _io_ is imported from skimage):

_io.imsave(s[&quot;outdir&quot;] + os.sep + s[&quot;filename&quot;] + &quot;\_BubbleBounds.png&quot;, mask.astype(np.uint8) \* 255)_

First, we can see that the location and filename consist of:

_s[&quot;outdir&quot;] + os.sep + s[&quot;filename&quot;]_

This should never be changed unless there is a strong reason to do so. Next we add an underscore followed by the name of the particular mask we&#39;re producing, in this case &quot;\_BubbleBounds.png&quot;. Afterwards, we provide the matrix to be saved, in this case a binary mask (0s and 1s) which is converted to 0 and 255 for easier downstream usage.

To have the new image type appear in the front-end user interface, the suffix needs to be manually added. Open global\_config.js, scroll to the definition of DEFAULT\_IMAGE\_EXTENSIONS (around line 20), and add the new suffix to the list. That&#39;s it!

# 7. Current modules

|                         |                                    |                                                                                                                                                                                                                                                                              | 
|-------------------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| File module             | Operations                         | Description                                                                                                                                                                                                                                                                  | 
| MorphologyModule.py     | removeSmallObjects                 | "Remove small items from the image. This is typically done for reducing small pixilar noise, dust, etc"                                                                                                                                                                      | 
|                         | fillSmallHoles                     | "Fill in small/medium sized ""holes"" in images. For example, lumen spaces in tubules often are detected as background and removed from the final mask. This module will fill them in."                                                                                      | 
| LightDarkModule.py      | getIntensityThresholdOtsu          | Thresholds the image based on dynamic Otsu threshold                                                                                                                                                                                                                         | 
|                         | getIntensityThresholdPercent       | Thresholds the image based on user supplied values. This is good for detecting where the issue is on the slide (non-white) and where folded tissue may be (very dark)                                                                                                        | 
| HistogramModule.py      | getHistogram                       | Makes a histogram image in rgb space                                                                                                                                                                                                                                         | 
|                         | compareToTemplates                 | Compares the image's histogram to template images provided by the user                                                                                                                                                                                                       | 
| DeconvolutionModule.py  | seperateStains                     | Performs stain deconvolution using skimage's built in matricies                                                                                                                                                                                                              | 
| ClassificationModule.py | pixelWise                          | Applies an RGB based classifier to the image whose values come from a user inputed TSV                                                                                                                                                                                       | 
|                         | byExampleWithFeatures              | "Computes features of template images provided by the user which have associated binary masks indicating positive and negative classes. Trained classifier is then used on images. Excellent for, e.g., pen detection (with texture) , cracks, etc"                          | 
| BubbleRegionByRegion.py | roiWise                            | Detect contours of lines of airbubbles on slide. Contains exemplar of how to use HistoQC to iteratively loop over very large images at high mag. (work in progress)                                                                                                          | 
| BrightContrastModule.py | getBrightnessGray                  | "Computes the average value of the image in gray colorspace, which ultimately represents how bright the image is perceived"                                                                                                                                                 | 
|                         | getBrightnessByChannelinColorSpace | Computes a triplet (one per color channel) in the desired color space. Useful for detecting outliers                                                                                                                                                                         | 
|                         | getContrast                        | Computes both RMS and Michelson contrast metrics                                                                                                                                                                                                                             | 
| PenMarkingModule.py     | identifyPenMarking                 | "Identities pen markings on a pixel by pixel basis by using user supplied tsv file of color values. This is usually suitable when the marking is very different from the staining (e.g., green/blue marker on pink tissue). DEPRECATED - Use ClassificationModule PixelWise" | 
| BlurDetectionModule.py  | identifyBlurryRegions              | Uses a laplace matrix to determine which regions in the image are likely blurry                                                                                                                                                                                              | 
| BasicModule.py          | getBasicStats                      | Pulls out metadata from image header                                                                                                                                                                                                                                         | 
|                         | getMag                             | Pulls out base magnification. This is required by HistoQC. In the future we'll add ability to predict magnification                                                                                                                                                          | 
|                         | finalComputations                  | Computes the final number of pixels available in the output image. Too high or low of a number often indicate incorrect processing or image outliers                                                                                                                         | 
|                         | finalProcessingSpur                | "Removes spurious morphology from the final mask. Essentially small ""arms"" of tissue are rounded off and removed"                                                                                                                                                          | 
|                         | finalProcessingArea                | "Removes larger islands from the output mask, e.g., isolated pieces of tissue"                                                                                                                                                                                               | 
| SaveModule.py           | saveFinalMask                      | Saves both the output mask from HistoQC but also the overlay on the original image                                                                                                                                                                                           | 
|                         | saveThumbnails                     | Save thumbnails for easier viewing. This needs to be completed for the UI to work                                                                                                                                                                                            | 
| AnnotationModule.py  |  xmlMask | Loads an Aperio XML file to mask out regions of the image, limitating artifact detection and metric computation to solely regions of interest |


# 8. Updates

2018-07-18: Added the functionality that pixel level metrics (e.g., number of blurry pixels) can be reported as aboslute numbers, relative to the mask size, or relative to the previous mask area. see [issue #115](https://github.com/choosehappy/HistoQC/issues/115)

# 9. Final notes

Below is a small list of additional tricks which may be useful:

1. In the config file, filenames are relative to the working directory, not the base directory. So either use absolute filenames or, the preferred way is to run histoqc from the histoqc directory and have as input the remote location of input files.

2. Since the user interface is not hosted, the files it needs are all required to be in exact locations. In the case of output files, there should be a directory inside ./UserInterface/Data which contains the output for the particular dataset run (or a link to that directory).  For example, a thumbnail for a run using this command:

C:/Research/code/HistoQC/qc\_pipeline.py -o ./output\_t30\_thresh -n 4 D:\Research\data\TCGA-BRCA\lnk\t30\\*.svs -c config\_first.ini --force

Needs to be located here:

HistoQC/UserInterface/Data/output\_t30\_thresh/TCGA-A2-A04X-01Z-00-DX1.E01A4522-67B3-4FEF-BD6B-99DFED9E7C85.svs/TCGA-A2-A04X-01Z-00-DX1.E01A4522-67B3-4FEF-BD6B-99DFED9E7C85.svs\_thumb\_small.png

HistoQC makes a reasonable effort to do this by creating a symlink from the output directory to the data directory.