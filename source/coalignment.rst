.. _coalignment:

=============================
Co-aligning SUIT Images
=============================

This page documents the notebook ``coalignment.ipynb`` from the
`SUIT_solar_workshops <https://github.com/soumyaroy799/SUIT_solar_workshops>`_
repository (workshop ``USO_Vikram_2026_Oct``). A sequence of SUIT
Region-of-Interest (RoI) images is loaded as a SunPy ``MapSequence`` and
co-aligned using template matching from ``sunkit-image``.

.. seealso::

   **Sample data and analysis:** the notebook, its data and the setup
   script are on GitHub at
   https://github.com/soumyaroy799/SUIT_solar_workshops.
   Run the notebook online:
   `Open in Colab <https://colab.research.google.com/github/soumyaroy799/SUIT_solar_workshops/blob/main/workshops/USO_Vikram_2026_Oct/notebooks/coalignment.ipynb>`__.

.. contents:: On this page
   :local:
   :depth: 2


Quick start
===========

**You need:** the environment from :ref:`analysis-setup`, and an
interactive plotting window (the notebook switches to one for you). The
sample data is downloaded automatically on first run.

**You get:** the SUIT RoI images co-aligned to one reference image, saved
to ``cache/mapsequence.pkl``.

Run the cells in order. You are asked to click on an image once:

.. list-table::
   :header-rows: 1
   :widths: 6 34 30 30

   * - #
     - Step
     - What you do
     - Result
   * - 1
     - `Loading SUIT images`_
     - Run the cells.
     - ``smaps``: all FITS files as a ``MapSequence``
   * - 2
     - `Making a template to co-align the maps`_
     - Click two opposite corners around a **sunspot**, then run the next
       cell.
     - ``template``: a small cut-out of the reference map
   * - 3
     - `Co-aligning the maps`_
     - Run the cell and check the result.
     - ``coaligned_maps``
   * - 4
     - `Saving and loading the co-aligned maps`_
     - Run the cells.
     - ``cache/mapsequence.pkl`` and ``loaded_maps``

To align other data, change the files loaded in step 1, the reference map
(``index_nb3``) in step 2, and the maps passed to ``co_align`` in step 3.


Environment setup
=================

The first two cells set up the environment and download the data needed.
You do not need to follow them in detail; the analysis starts in
:ref:`coalign-imports`.

The first cell finds the top folder of the repository, called ``ROOT``.
The notebook needs it because the helper module ``workshop_setup.py`` and
the data folders are located relative to that folder.

.. code-block:: python

   import sys
   import subprocess
   from pathlib import Path
   
   IN_COLAB = "google.colab" in sys.modules
   
   REPO_URL = "https://github.com/soumyaroy799/SUIT_solar_workshops.git"
   
   if IN_COLAB:
   
       ROOT = Path("SUIT_solar_workshops")
   
       if not ROOT.exists():
   
           print("Cloning workshop repository...")
   
           subprocess.run(
               ["git", "clone", REPO_URL],
               check=True,
           )
   
       ROOT = ROOT.resolve()
   
   else:
   
       ROOT = Path.cwd().resolve()
   
       while ROOT.name != "SUIT_solar_workshops":
   
           if ROOT.parent == ROOT:
   
               raise RuntimeError(
                   "Please run inside "
                   "SUIT_solar_workshops"
               )
   
           ROOT = ROOT.parent
   
   import sys
   
   sys.path.insert(
       0,
       str(ROOT),
   )

What the cell does, step by step:

1. **Detect Colab.** ``IN_COLAB`` is ``True`` when the module
   ``google.colab`` is loaded, which only happens inside Google Colab.
2. **In Colab**, the notebook starts in an empty machine, so the
   repository is not there yet. If the folder ``SUIT_solar_workshops`` does
   not exist, the cell runs ``git clone`` to download it. ``ROOT`` is set to
   the full path of the cloned folder.
3. **On your own computer**, the cell starts from the current working
   directory (normally ``workshops/USO_Vikram_2026_Oct/notebooks/``) and
   moves up one parent folder at a time until it reaches a folder named
   ``SUIT_solar_workshops``. That folder becomes ``ROOT``.
4. If it reaches the top of the file system (``ROOT.parent == ROOT``)
   without finding that folder, it stops with
   ``RuntimeError: Please run inside SUIT_solar_workshops``. To fix this,
   start Jupyter from inside the cloned repository, and do not rename the
   ``SUIT_solar_workshops`` folder.
5. **Add ``ROOT`` to the import path.** ``sys.path.insert(0, str(ROOT))``
   puts the repository root first in the list of places Python searches for
   modules, so the next cell can run ``from workshop_setup import
   setup_workshop``.

After this cell, ``ROOT`` is a ``pathlib.Path`` such as
``/home/user/SUIT_solar_workshops``.

The second cell calls ``setup_workshop`` (see :ref:`analysis-setup`), which
selects an interactive plotting backend and downloads the data if it is not
already present. It returns the workshop, data and light-curve data
directories.

.. code-block:: python

   from workshop_setup import setup_workshop
   
   WORKSHOP_DIR, DATA_DIR, DATA_LCURVE_DIR = setup_workshop(ROOT)

Output from the workshop run:

.. code-block:: text

   Qt backend enabled
   Workshop data already available (19 FITS files found).
   Light-curve data already available (816 FITS files found).


.. _coalign-imports:

Imports
=======

.. code-block:: python

   import numpy as np
   import pickle
   import time
   import matplotlib.pyplot as plt
   from astropy.io import fits
   from glob import glob
   from sunpy.map import Map
   from datetime import datetime
   import matplotlib.patches as patches
   from matplotlib.widgets import RectangleSelector
   import astropy.units as u
   from astropy.coordinates import SkyCoord
   import matplotlib.patches as patches
   
   from sunkit_image.coalignment import (
       calculate_match_template_shift as cal_shift
   )
   from sunkit_image.coalignment import apply_shifts
   
   from sunpy.coordinates import get_horizons_coord
   from sunpy.map import get_observer_meta
   
   import warnings
   warnings.filterwarnings("ignore")
   
   from copy import deepcopy


Helper functions
================

.. code-block:: python

   def co_align(map_sequence, template, layer_index=0, clip=False):
       """
       Co-align a map sequence to a template.
   
       Parameters
       ----------
       map_sequence : sequence of sunpy.map.Map
       template : sunpy.map.Map
           Template used for cross-correlation.
       layer_index : int, optional
           Reference layer in the sequence.
       clip : bool, optional
           Clip edge pixels affected by shifting.
   
       Returns
       -------
       list
           Co-aligned maps.
       """
   
       shifts = cal_shift(
           map_sequence,
           layer_index=layer_index,
           template=template
       )
   
       plate_scale = map_sequence[0].scale[0]
   
       return apply_shifts(
           map_sequence,
           xshift=-shifts["x"] / plate_scale,
           yshift=-shifts["y"] / plate_scale,
           clip=clip,
       )
   
   def start_roi_selection(sunpy_map):
       """
       Display a map and collect two mouse clicks.
   
       Returns
       -------
       fig, ax, roi
       """
   
       roi = {
           "clicks": [],
       }
   
       fig = plt.figure(figsize=(8, 8))
       ax = fig.add_subplot(projection=sunpy_map)
   
       sunpy_map.plot(axes=ax)
   
       ax.set_title(
           "Click two opposite corners of the ROI"
       )
   
       def onclick(event):
   
           if (
               event.xdata is None
               or event.ydata is None
           ):
               return
   
           roi["clicks"].append(
               (event.xdata, event.ydata)
           )
   
           print(
               f"Point {len(roi['clicks'])}: "
               f"({event.xdata:.1f}, "
               f"{event.ydata:.1f})"
           )
   
           if len(roi["clicks"]) == 2:
   
               (x1, y1), (x2, y2) = roi["clicks"]
   
               xmin = min(x1, x2)
               xmax = max(x1, x2)
   
               ymin = min(y1, y2)
               ymax = max(y1, y2)
   
               rect = patches.Rectangle(
                   (xmin, ymin),
                   xmax - xmin,
                   ymax - ymin,
                   fill=False,
                   linewidth=2,
                   color="red",
               )
   
               ax.add_patch(rect)
   
               fig.canvas.draw_idle()
   
               print(
                   "\nROI selected."
                   "\nRun create_submap()"
               )
   
       fig.canvas.mpl_connect(
           "button_press_event",
           onclick,
       )
   
       plt.show()
   
       return fig, ax, roi
   
   def create_submap(
       sunpy_map,
       roi,
   ):
       """
       Create a submap from ROI clicks.
       """
   
       if len(roi["clicks"]) != 2:
   
           raise RuntimeError(
               "ROI not yet selected."
           )
   
       (x1, y1), (x2, y2) = roi["clicks"]
   
       xmin = min(x1, x2)
       xmax = max(x1, x2)
   
       ymin = min(y1, y2)
       ymax = max(y1, y2)
   
       bottom_left = u.Quantity(
           [xmin, ymin],
           u.pixel,
       )
   
       top_right = u.Quantity(
           [xmax, ymax],
           u.pixel,
       )
   
       return sunpy_map.submap(
           bottom_left=bottom_left,
           top_right=top_right,
       )

.. py:function:: co_align(map_sequence, template, layer_index=0, clip=False)

   Co-align a map sequence to a template.

   :param map_sequence: Sequence of ``sunpy.map.Map`` to align.
   :param template: ``sunpy.map.Map`` used as the template for
                    cross-correlation.
   :param int layer_index: Reference layer in the sequence.
   :param bool clip: Clip edge pixels affected by shifting.
   :returns: The co-aligned maps.

   Shifts are measured with ``calculate_match_template_shift``, converted
   from arcsec to pixels using the plate scale of the first map, and applied
   with ``apply_shifts``.

.. py:function:: start_roi_selection(sunpy_map)

   Display a map and collect two mouse clicks, which mark opposite corners
   of the RoI. After the second click the RoI is drawn as a red rectangle
   and the message "ROI selected. Run create_submap()" is printed.

   :returns: ``fig, ax, roi``. ``roi["clicks"]`` holds the clicked
             ``(x, y)`` pixel positions.

.. py:function:: create_submap(sunpy_map, roi)

   Create a submap from the RoI clicks.

   :raises RuntimeError: ``"ROI not yet selected."`` if fewer than two
                         points have been clicked.


Loading SUIT images
===================

This section loads a sequence of SUIT RoI images into a SunPy
``MapSequence``. These images are used to demonstrate image co-alignment.

SUIT (Solar Ultraviolet Imaging Telescope) is one of the remote-sensing
payloads on board Aditya-L1. It observes the Sun in 11 ultraviolet
passbands (8 narrow-band and 3 broad-band filters) covering 200–400 nm.
SUIT takes both full-disk and Region-of-Interest observations; RoI
observations allow high-cadence studies of solar activity in selected
regions. For a detailed description of SUIT, its observing modes, filters
and science objectives, see
`Tripathi et al. (2025) <https://link.springer.com/article/10.1007/s11207-025-02423-1>`_.

The example data for this workshop is in:

.. code-block:: text

   workshops/USO_Vikram_2026_Oct/data/

The following cell loads every FITS file in this directory into a SunPy
``MapSequence`` and displays it:

.. code-block:: python

   files = sorted(DATA_DIR.glob("*.fits"))
   
   smaps = Map([str(f) for f in files], sequence=True)
   
   smaps.peek()

Display the first eight maps:

.. code-block:: python

   smaps[:8].peek()

.. figure:: workshop/coalign_roi_maps.png
   :alt: The eight SUIT RoI images, one per narrow-band filter
   :width: 100%

   ``smaps[:8]``: the eight RoI images (the notebook shows these with an
   interactive animator).

.. note::

   ``MapSequence`` orders the maps by observation time, not by file name.
   For this data, indices 0–7 are the RoI images in the order NB06, NB07,
   NB08, NB01, NB04, NB03, NB02, NB05, and indices 8 and above are the
   full-disk images. So ``smaps[1]`` is NB07, and ``smaps[:7]`` (used in
   :ref:`coalign-run`) covers every RoI filter except NB05.


Making a template to co-align the maps
======================================

Cautions when making a template:

1. Pick a region that does not change and looks similar in all the images
   in your map sequence.
2. Always pick a region that is smaller than the map.
3. Sunspots are a good choice when co-aligning different filters, as they
   appear in all filters with a fairly similar structure.

In the next cell you select a region on one of the maps by clicking two
opposite corners:

.. code-block:: python

   index_nb3 = 1
   
   fig, ax, roi = start_roi_selection(
       smaps[index_nb3]
   )

The cell after that creates the submap from your selection and plots it.
If you do not like the template, re-select it by running the cells again.

.. code-block:: python

   template = create_submap(
       smaps[index_nb3],
       roi,
   )
   
   template.peek()

The region selected in the workshop run:

.. code-block:: text

   Point 1: (442.9, 542.4)
   Point 2: (583.5, 434.9)

   ROI selected.
   Run create_submap()

.. figure:: workshop/coalign_template.png
   :alt: Reference map with the selected RoI, and the resulting template
   :width: 100%

   Left: ``smaps[index_nb3]`` with the selected region. Right: the
   template.


.. _coalign-run:

Co-aligning the maps
====================

.. code-block:: python

   coaligned_maps = co_align(smaps[:7],template=template,layer_index=index_nb3)
   coaligned_maps.peek()

.. figure:: workshop/coalign_before_after.png
   :alt: Template region in each filter before and after co-alignment
   :width: 100%

   The template region cut from each map before (top) and after (bottom)
   co-alignment. The cyan line is the 50% contour of the template.

Shifts measured in the workshop run, in arcsec:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Filter
     - x shift
     - y shift
   * - NB06
     - 0.23
     - −1.72
   * - NB07 (reference, ``index_nb3``)
     - 0.00
     - 0.00
   * - NB08
     - −1.49
     - 3.42
   * - NB01
     - −6.01
     - −0.70
   * - NB04
     - −4.61
     - −2.72
   * - NB03
     - −1.98
     - −3.01
   * - NB02
     - −0.65
     - −4.89

If the maps are not co-aligned properly, go back and select a new template.
Have fun!

The same procedure can be used for data from other observatories, for
example AIA or EUI.


Saving and loading the co-aligned maps
======================================

The co-aligned maps can be saved to a single file, so you do not have to
repeat the process:

.. code-block:: python

   CACHE_DIR = WORKSHOP_DIR / "cache"
   CACHE_DIR.mkdir(parents=True,exist_ok=True,)
   
   with open(CACHE_DIR / "mapsequence.pkl","wb",) as f:
       pickle.dump(coaligned_maps,f,)

You can load the pickled map sequence later and use it as you see fit:

.. code-block:: python

   with open(CACHE_DIR / "mapsequence.pkl","rb",) as f:
       loaded_maps = pickle.load(f)

.. code-block:: python

   loaded_maps.peek()
