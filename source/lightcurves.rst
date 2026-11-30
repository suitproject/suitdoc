.. _lightcurves:

====================================
Multi-filter Light Curves of a Flare
====================================

This page documents the notebook ``lcurve.ipynb`` from the
`SUIT_solar_workshops <https://github.com/soumyaroy799/SUIT_solar_workshops>`_
repository (workshop ``USO_Vikram_2026_Oct``). SUIT RoI time series in the
eight narrow-band filters are exposure-normalised, co-aligned across filters
and in time, and integrated over a flare mask to give light curves.

.. seealso::

   **Sample data and analysis:** the notebook, its data and the setup
   script are on GitHub at
   https://github.com/soumyaroy799/SUIT_solar_workshops.
   Run the notebook online:
   `Open in Colab <https://colab.research.google.com/github/soumyaroy799/SUIT_solar_workshops/blob/main/workshops/USO_Vikram_2026_Oct/notebooks/lcurve.ipynb>`__.

.. contents:: On this page
   :local:
   :depth: 2


Quick start
===========

**You need:** the environment from :ref:`analysis-setup`, and an
interactive plotting window (the notebook switches to one for you). The
light-curve data (about 780 MB) is downloaded automatically on first run.

**You get:** light curves of a flare in NB06 and NB03, summed over the same
pixels in both filters.

Run the cells in order. You are asked to click on the images four times:

.. list-table::
   :header-rows: 1
   :widths: 6 34 30 30

   * - #
     - Step
     - What you do
     - Result
   * - 1
     - `Loading the data`_
     - Run the cell.
     - ``smaps``: 51 normalised, cropped frames per filter
   * - 2
     - `Aligning the first image of each filter`_
     - Click two corners around the **sunspot** on NB06.
     - Frame 0 of every filter aligned to NB06
   * - 3
     - `Aligning each time sequence`_ (NB06, then NB03)
     - For each: click two corners around a stable feature, then click the
       template window to start.
     - ``coaligned_maps1`` (NB06), ``coaligned_maps2`` (NB03)
   * - 4
     - `Flare mask`_
     - Run the cells. Optionally change ``j`` (frame) or ``.60`` (level).
     - ``mask``: pixels inside the 60% contour of NB03 frame 24
   * - 5
     - `Light curves`_
     - Run the cells.
     - ``time1, lc1`` (NB06) and ``time2, lc2`` (NB03), and two plots

.. tip::

   A template works best on a feature that is present and unchanged in
   every frame, such as a sunspot. After each alignment, check the
   displayed result; if features still move, run the step again with a
   different region.


Environment setup
=================

These cells are the same as in :ref:`coalignment`. The first finds the top
folder of the repository, ``ROOT``, where ``workshop_setup.py`` and the data
folders are located:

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

In Google Colab (``IN_COLAB`` is ``True``) the cell clones the repository
if it is not already there. On your own computer it starts from the current
directory and moves up one folder at a time until it reaches
``SUIT_solar_workshops``; if it reaches the top of the file system first, it
raises ``RuntimeError: Please run inside SUIT_solar_workshops``. Finally it
adds ``ROOT`` to ``sys.path`` so that ``workshop_setup`` can be imported.
See :ref:`coalignment` for a step-by-step explanation.

The second calls ``setup_workshop`` (see :ref:`analysis-setup`):

.. code-block:: python

   from workshop_setup import setup_workshop
   
   WORKSHOP_DIR, DATA_DIR, DATA_LCURVE_DIR = setup_workshop(ROOT)

Output from the workshop run:

.. code-block:: text

   Qt backend enabled
   Workshop data already available (19 FITS files found).
   Light-curve data already available (816 FITS files found).

The data used here is in ``workshops/USO_Vikram_2026_Oct/data_lcurve/``:
one folder per filter (``nb01`` … ``nb08``), each holding 51 RoI frames of
704 × 704 pixels taken on 2024-02-22 between about 21:59 and 23:00 UT.


Imports
=======

.. code-block:: python

   import numpy as np
   import matplotlib.pyplot as plt
   from astropy.io import fits
   from glob import glob
   from sunpy.map import Map
   from datetime import datetime
   
   import astropy.units as u
   from astropy.coordinates import SkyCoord
   from matplotlib.path import Path
   from sunpy import timeseries as ts
   from tqdm import *
   import matplotlib.patches as patches
   import matplotlib.dates as mdates
   
   
   from sunkit_image.coalignment import calculate_match_template_shift as cal_shift
   from sunkit_image.coalignment import apply_shifts 
   
   from matplotlib.lines import Line2D
   from matplotlib.colors import PowerNorm
   import csv
   from sunpy import timeseries as ts
   
   import warnings
   warnings.filterwarnings('ignore')


Helper functions
================

The next cell defines the functions used along the way. ``exp_norm``
normalises the data by exposure (new data = old data / exposure) and also
changes the exposure time in the header. The RoI selection functions are the
same as in :ref:`coalignment`.

.. code-block:: python

   def exp_norm(map_sequence):
       mod_rois = []
       for smap in tqdm(map_sequence):
           esf = (smap.meta['cmd_expt'])/1e3 #exposure scaling factor. The header exp. time is saved in ms
           data = smap.data/esf   
           data[data<0] = 0 #removing the negative off-disk values
           smap.meta['cmd_expt'] = 1000 #changing the exposure to 1 sec
           mod_rois.append(Map(data,smap.meta))
       mod_rois = Map(mod_rois,sequence=True)
       return mod_rois
   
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
   
   def co_align(map_sequence,template,layer_index=0,clip=False):
       
       shifts = cal_shift(map_sequence,layer_index=layer_index,template=template)
   
       plate_scale = map_sequence[0].scale[0]
       dx = -shifts["x"] / plate_scale
       dy = -shifts["y"] / plate_scale
       coaligned_maps = apply_shifts(map_sequence, xshift=dx, yshift=dy,clip=clip)
       return coaligned_maps
   
   def make_lc(mask,map_sequence):
       lc=[];time=[]
       for smap in map_sequence:
           data = smap.data
           lc.append( np.sum(data[mask]) )
           time.append(datetime.strptime(smap.meta['DHOBT_DT'].split('.')[0],"%Y-%m-%dT%H:%M:%S")) 
       return time,lc
   
   # crops the maps in the mapsequence using the corners of the sample map provided.
   
   def crop_maps(mc,sample):
       z=[]
       b_left =  sample.bottom_left_coord
       t_right = sample.top_right_coord
       x1,y1 = sample.world_to_pixel(b_left)
       x2,y2 = sample.world_to_pixel(t_right)
       for temp in mc:
           z.append(temp.submap(bottom_left = [x1,y1]*u.pix,top_right = [x2,y2]*u.pix))  
       z=Map(z,sequence=True)
       return z
   
   def align(mc, index=0):
   
       # Select two opposite corners of the ROI
       fig, ax, roi = start_roi_selection(mc[index])
   
       # Wait for ROI selection to finish
       while len(roi["clicks"]) < 2:
           plt.pause(0.1)
   
       plt.close(fig)
   
       # Create the SunPy template from the selected ROI
       template = create_submap(mc[index], roi)
   
       # Display the template and wait for confirmation
       fig, ax = plt.subplots(
           figsize=(8, 8),
           subplot_kw={"projection": template}
       )
       template.plot(axes=ax)
       ax.set_title(
           "Click anywhere to close the template and begin coalignment",
           fontweight="bold",
           color="red"
       )
       plt.waitforbuttonpress()
       plt.close(fig)
   
       # Align the sequence
       aligned = co_align(
           map_sequence=mc,
           layer_index=index,
           template=template,
           clip=False
       )
   
       aligned.peek()
       plt.show()
   
       return aligned

.. py:function:: exp_norm(map_sequence)

   Divide each map by its exposure time in seconds (the ``cmd_expt`` header
   value is in ms), set negative values to 0, and set ``cmd_expt`` to
   1000 (1 s).

   :returns: A new ``MapSequence``.

.. py:function:: make_lc(mask, map_sequence)

   For each map, sum the data inside ``mask``, and read the time from
   ``DHOBT_DT``.

   :returns: ``time, lc`` (lists of ``datetime`` and summed values).

.. py:function:: crop_maps(mc, sample)

   Crop every map in ``mc`` using the corners of ``sample``.

.. py:function:: align(mc, index=0)

   Select a template on ``mc[index]`` with two clicks, show the template
   (click anywhere on it to close it and start), then co-align the whole
   sequence with :py:func:`co_align` and display the result.

   :returns: The co-aligned sequence.


Loading the data
================

Load the data for the different filters as SunPy maps. NB03 is loaded
first; its first frame is the reference used to crop every filter. Each
sequence is exposure-normalised with :py:func:`exp_norm` and cropped with
:py:func:`crop_maps`.

.. code-block:: python

   smaps = {}
   
   # 1. Load NB03 first to establish the reference map
   files3 = sorted(
       (DATA_LCURVE_DIR / "nb03").glob("*NB03.fits")
   )
   
   if not files3:
       raise FileNotFoundError("No NB03 FITS files found.")
   
   maps3 = exp_norm(Map(files3, sequence=True))
   smaps["nb03"] = crop_maps(maps3, maps3[0])
   
   reference_map = smaps["nb03"][0]
   
   print(f"Loaded NB03: {len(files3)} maps")
   
   # 2. Load the remaining filters using NB03 as the reference
   for i in range(1, 9):
       if i == 3:
           continue
   
       nb = f"nb{i:02d}"
   
       files = sorted(
           (DATA_LCURVE_DIR / nb).glob(f"*NB{i:02d}.fits")
       )
   
       if not files:
           raise FileNotFoundError(f"No files found for {nb.upper()}")
   
       maps = exp_norm(Map(files, sequence=True))
       smaps[nb] = crop_maps(maps, reference_map)
   
       print(f"Loaded {nb.upper()}: {len(files)} maps")

Output:

.. code-block:: text

   Loaded NB03: 51 maps
   Loaded NB01: 51 maps
   Loaded NB02: 51 maps
   Loaded NB04: 51 maps
   Loaded NB05: 51 maps
   Loaded NB06: 51 maps
   Loaded NB07: 51 maps
   Loaded NB08: 51 maps

.. code-block:: python

   smaps['nb06'].peek()

.. figure:: workshop/lcurve_filters.png
   :alt: Frame 0 of each of the eight narrow-band filters
   :width: 100%

   Frame 0 of each filter after normalisation and cropping (the notebook
   displays ``smaps['nb06']`` with an interactive animator).


Aligning the first image of each filter
=======================================

Align the first image of each filter with each other.

.. code-block:: python

   # Make a MapSequence of the first image from each filter
   temp = Map(
       [smaps[f"nb{i:02d}"][0] for i in range(1, 9)],
       sequence=True
   )
   
   # Create a dictionary mapping filter names to their indices
   filter_index = {
       tmap.meta["ftr_name"]: i
       for i, tmap in enumerate(temp)
   }
   
   filter_index

Output:

.. code-block:: text

   {'NB06': 0,
    'NB07': 1,
    'NB08': 2,
    'NB01': 3,
    'NB04': 4,
    'NB03': 5,
    'NB02': 6,
    'NB05': 7}

Select the template region on the NB06 image:

.. code-block:: python

   fig, ax, roi = start_roi_selection(
       temp[filter_index["NB06"]]
   )

.. code-block:: python

   template = create_submap(
       temp[filter_index["NB06"]],
       roi,
   )
   
   template.peek()

.. figure:: workshop/lcurve_filter_template.png
   :alt: NB06 frame 0 with the selected RoI, and the template
   :width: 100%

   The selected region on the NB06 image and the resulting template.

.. code-block:: python

   # Align all filter images to the NB03 image using the ROI template
   
   index = filter_index["NB06"]
   
   temp_2 = co_align(
       temp,
       layer_index=index,
       template=template
   )
   
   temp_2.peek()

.. figure:: workshop/lcurve_filter_alignment.png
   :alt: Sunspot cut-out in each filter before and after alignment
   :width: 100%

   The template region in the first image of each filter, before (top) and
   after (bottom) alignment. The cyan line outlines the umbra in the NB06
   template. Measured offsets: NB07 (1.24″, −1.85″), NB08 (−0.99″,
   1.93″); all other filters within 0.1″.

.. code-block:: python

   # Replace the first map of each filter with its aligned version
   
   for i in range(1, 9):
       nb = f"nb{i:02d}"
   
       filter_name = smaps[nb][1].meta["ftr_name"]
       aligned_index = filter_index[filter_name]
   
       smaps[nb].maps[0] = temp_2[aligned_index]


Aligning each time sequence
===========================

Each call to :py:func:`align` asks for a template on frame 0, then aligns
the sequence.

.. code-block:: python

   # Align the NB01 time sequence
   coaligned_maps1 = align(smaps["nb06"])

Output:

.. code-block:: text

   Point 1: (273.8, 220.1)
   Point 2: (418.9, 98.9)
   
   ROI selected.
   Run create_submap()

.. code-block:: python

   coaligned_maps2 = align(smaps["nb03"])

Output:

.. code-block:: text

   Point 1: (373.2, 505.8)
   Point 2: (560.6, 360.6)
   
   ROI selected.
   Run create_submap()

.. figure:: workshop/lcurve_nb03_template.png
   :alt: NB03 frame 0 with the region selected in the workshop run, and the template
   :width: 100%

   The region selected on NB03 frame 0 in the workshop run, and the
   resulting template.

.. code-block:: python

   coaligned_maps1.peek()

.. figure:: workshop/lcurve_timeseries_shifts.png
   :alt: Measured x and y shift of every frame for NB06 and NB03
   :width: 100%

   Shift of each frame relative to frame 0, as measured in the two
   :py:func:`align` calls.

.. note::

   **Check the shifts.** With the NB03 region selected in the workshop run
   (faint network, upper right of the field), the measured shift is zero
   for frames 0–31, although the image drifts by up to about 15″ over those
   frames. Those frames are therefore not aligned. Selecting the sunspot
   instead tracks the drift throughout:

   .. figure:: workshop/lcurve_template_choice.png
      :alt: NB03 y shift for the notebook's region and for a sunspot template
      :width: 80%

      NB03 y shift for the region selected in the workshop run and for a
      sunspot template.

   .. figure:: workshop/lcurve_timeseries_alignment.png
      :alt: NB03 sunspot at five times, before and after alignment
      :width: 100%

      NB03 sunspot at five times, before (top) and after (bottom)
      alignment with the region selected in the workshop run. The cyan
      cross marks the umbra position in frame 0. Frames 15 and 30 are
      left unaligned; frames 40 and 50 are only partly corrected.


Flare mask
==========

Take a 60% contour at the peak of the flare in the NB03 filter. Here the
peak is around NB03 frame 24. You can choose a different frame, but the
light curves will change.

Finding the peak frame
----------------------

.. note::

   This step is not in the workshop notebook. It shows how the peak frame
   (``j = 24`` below) can be found instead of picked by eye. Paste the two
   cells into the notebook just before the contour cell.

Use the **NB03 (Mg II k)** data for this, that is the co-aligned NB03
sequence ``coaligned_maps2``. The flare is brightest and has the highest
contrast in NB03, and the flare mask below is also made from NB03, so the
peak frame must come from the same filter.

To find the frame where the flare is brightest:

1. Draw a rectangular box with the mouse that covers the whole flare
   region.
2. In every frame, add up the intensity of all pixels inside the box.
3. Plot this sum against frame number. The frame with the highest value is
   the peak frame.

The box must enclose all the flare emission, but not much more. A bigger
box adds quiet-Sun intensity that does not change, which flattens the
curve. Use the co-aligned sequence, so the box stays on the same part of
the Sun in every frame.

Step 1: select the box
^^^^^^^^^^^^^^^^^^^^^^

The next cell shows, for each pixel, its brightest value over all frames.
This way every part of the flare is visible at once, even if the flare
ribbons move or grow over time. Select the box with matplotlib's
``RectangleSelector``: **press the left mouse button at one corner of the
flare region, drag to the opposite corner and release.** A red box appears.
You can drag the box to move it, or drag its handles to resize it, until
you run the next cell. As with the other selections, this needs an
interactive plotting window (see :ref:`analysis-setup`).

.. code-block:: python

   from matplotlib.widgets import RectangleSelector
   
   def select_flare_box(map_sequence):
       """
       Show the brightest value of each pixel over all frames, and let the
       user drag a box around the flare region with the mouse.
   
       The box corners are stored in the returned dictionary as
       box['x1'], box['y1'] (bottom left) and box['x2'], box['y2'] (top right).
       The box can be moved or resized until the next cell is run.
       """
       max_image = np.max([smap.data for smap in map_sequence], axis=0)
       box = {}
   
       fig, ax = plt.subplots()
       ax.imshow(max_image, origin='lower')
       ax.set_title('Drag a box around the flare region', fontweight='bold')
   
       def onselect(eclick, erelease):
           box['x1'], box['x2'] = sorted([int(eclick.xdata), int(erelease.xdata)])
           box['y1'], box['y2'] = sorted([int(eclick.ydata), int(erelease.ydata)])
           print(f"Box: x {box['x1']}-{box['x2']}, y {box['y1']}-{box['y2']}. "
                 "Run find_peak_frame()")
   
       # keep a reference to the selector, otherwise it stops responding
       box['selector'] = RectangleSelector(ax, onselect, interactive=True,
                                           useblit=True, button=[1],
                                           props=dict(edgecolor='red', fill=False, lw=2))
       plt.show()
       return box
   
   box = select_flare_box(coaligned_maps2)

.. py:function:: select_flare_box(map_sequence)

   :param map_sequence: Co-aligned NB03 ``MapSequence``
                        (``coaligned_maps2``).
   :returns: ``box``, a dictionary that holds the box corners ``x1``,
             ``y1``, ``x2``, ``y2`` (pixels) once a box has been drawn.

After drawing the box, the cell prints its corners:

.. code-block:: text

   Box: x 100-400, y 0-220. Run find_peak_frame()

.. figure:: workshop/lcurve_peak_box.png
   :alt: Brightest value of each NB03 pixel over all frames, with the
         selected box around the flare
   :width: 70%

   Box selection on the brightest value of each NB03 pixel over all
   frames. The handles on the box can be dragged to adjust it.

Step 2: find the peak frame
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: python

   def find_peak_frame(map_sequence, box):
       """
       Find the frame where the flare is brightest.
   
       Sums the data inside the selected box in every frame, plots the box
       on the brightest frame and the summed intensity against frame index,
       and returns the index of the brightest frame.
       """
       if 'x1' not in box:
           raise RuntimeError("Box not yet selected.")
       x1, y1, x2, y2 = box['x1'], box['y1'], box['x2'], box['y2']
   
       box_lc = [np.sum(smap.data[y1:y2, x1:x2]) for smap in map_sequence]
       peak = int(np.argmax(box_lc))
       time = map_sequence[peak].meta['DHOBT_DT'].split('.')[0]
   
       fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(11, 4.5))
       ax1.imshow(map_sequence[peak].data, origin='lower')
       ax1.add_patch(patches.Rectangle((x1, y1), x2 - x1, y2 - y1,
                                       fill=False, lw=2, color='red'))
       ax1.set_title(f'Frame {peak} at {time}', fontweight='bold')
       ax2.plot(box_lc, marker='.')
       ax2.axvline(peak, color='r', ls='--', label=f'Peak: frame {peak}')
       ax2.set_xlabel('Frame index')
       ax2.set_ylabel('Summed intensity in the box')
       ax2.set_title('Intensity in the box', fontweight='bold')
       ax2.legend(frameon=False)
       fig.tight_layout()
       plt.show()
       return peak
   
   peak = find_peak_frame(coaligned_maps2, box)
   print(f'Peak frame: {peak}')

.. py:function:: find_peak_frame(map_sequence, box)

   :param map_sequence: Co-aligned NB03 ``MapSequence``
                        (``coaligned_maps2``).
   :param dict box: The box returned by :py:func:`select_flare_box`.
   :returns: Index of the frame with the highest summed intensity.
   :raises RuntimeError: ``"Box not yet selected."`` if no box has been
                         drawn.

Output:

.. code-block:: text

   Peak frame: 24

.. figure:: workshop/lcurve_peak_frame.png
   :alt: Left: NB03 frame 24 with the box around the flare. Right: summed
         intensity in the box against frame index, peaking at frame 24.
   :width: 100%

   Left: the selected box on the peak frame. Right: summed NB03 intensity
   in the box. The flare rises sharply after frame 18 and peaks at frame 24
   (22:29:07 UT), the frame used below.

If the curve has no clear peak, or the peak is at the first or last frame,
the box probably misses part of the flare: run the two cells again and draw
a different box. You can then write ``j = peak`` in the next cell instead
of ``j = 24``.

Making the mask
---------------

.. code-block:: python

   # Here we are taking a 60% contour during the peak of the flare in NB03 filter. In this case the peak is around 24th NB03 frame. 
   # Feel free to choose any other frame as well but it will change the ligtcurves that you will get. 
   
   j = 24
   time = coaligned_maps2[j].meta['DHOBT_DT'].split('.')[0]
   plt.figure()
   contour_level = np.max(coaligned_maps2[j].data)*.60
   contours = plt.contour(coaligned_maps2[j].data,levels=[contour_level],colors='red')
   plt.imshow(coaligned_maps2[j].data,origin='lower')
   plt.title(f'Frame {j}: with 60% contour in NB03 at {time}',fontweight='bold')
   plt.show()

.. figure:: workshop/lcurve_contour.png
   :alt: NB03 frame 24 with the 60% contour
   :width: 70%

   NB03 frame 24 (22:29:07 UT) with the 60% contour.

Create a mask from the contour:

.. code-block:: python

   # creating a mask for the contour
   path = contours.get_paths()[0]
   data = coaligned_maps1[j].data
   mask = np.zeros(data.shape, dtype=bool)
   x, y = np.meshgrid(np.arange(data.shape[1]), np.arange(data.shape[0]))
   points = np.vstack((x.flatten(), y.flatten())).T 
   mask = path.contains_points(points).reshape(data.shape)
   plt.figure()
   plt.imshow(mask,origin='lower')
   plt.title('Mask for 60% contour',fontweight='bold')
   plt.show()

.. figure:: workshop/lcurve_mask.png
   :alt: Mask made from the 60% contour
   :width: 70%

   The mask (4,506 pixels).


Light curves
============

.. code-block:: python

   time1,lc1 = make_lc(mask,coaligned_maps1)
   time2,lc2 = make_lc(mask,coaligned_maps2)

Plot both light curves on the same axis:

.. code-block:: python

   fig = plt.figure()
   ax = fig.add_subplot()
   
   ax.plot(time1, lc1, label='NB06')
   ax.plot(time2, lc2, label='NB03')
   ax.xaxis.set_major_formatter(mdates.DateFormatter('%H:%M'))
   ax.legend(loc='best', frameon=False)
   fig.autofmt_xdate()
   plt.show()

.. figure:: workshop/lcurve_shared_axis.png
   :alt: NB06 and NB03 light curves on one y-axis
   :width: 70%

   NB06 and NB03 on one axis.

Plot NB03 on a second y-axis, to compare the shapes:

.. code-block:: python

   fig = plt.figure()
   ax = fig.add_subplot()
   
   ax.plot(time1, lc1, label='NB06')
   
   ax2 = ax.twinx()
   ax2.plot(time2, lc2, label='NB03', color='r')
   
   ax.xaxis.set_major_formatter(mdates.DateFormatter('%H:%M'))
   
   # Combine legends from both axes
   lines1, labels1 = ax.get_legend_handles_labels()
   lines2, labels2 = ax2.get_legend_handles_labels()
   
   ax.legend(lines1 + lines2, labels1 + labels2,
             loc='best', frameon=False)
   
   fig.autofmt_xdate()
   plt.show()

.. figure:: workshop/lcurve_twin_axis.png
   :alt: NB06 and NB03 light curves with separate y-axes
   :width: 70%

   NB06 (left axis) and NB03 (right axis). NB03 peaks at 22:29 UT; NB06
   peaks at 22:31 UT.
