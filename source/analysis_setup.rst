.. _analysis-setup:

===================================
Analysis Environment and Data Setup
===================================

The analysis pages in this guide (:ref:`coalignment` and :ref:`lightcurves`)
follow the notebooks in the
`SUIT_solar_workshops <https://github.com/soumyaroy799/SUIT_solar_workshops>`_
repository (workshop ``USO_Vikram_2026_Oct``). This page covers the software
and data they need.

.. seealso::

   **Sample data and analysis:** the notebooks, the sample data download
   and the setup script are on GitHub at
   https://github.com/soumyaroy799/SUIT_solar_workshops.

.. contents:: On this page
   :local:
   :depth: 2


Source notebooks
================

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Notebook
     - Documented in
     - Run online
   * - ``coalignment.ipynb``
     - :ref:`coalignment`
     - `Open in Colab
       <https://colab.research.google.com/github/soumyaroy799/SUIT_solar_workshops/blob/main/workshops/USO_Vikram_2026_Oct/notebooks/coalignment.ipynb>`__
   * - ``lcurve.ipynb``
     - :ref:`lightcurves`
     - `Open in Colab
       <https://colab.research.google.com/github/soumyaroy799/SUIT_solar_workshops/blob/main/workshops/USO_Vikram_2026_Oct/notebooks/lcurve.ipynb>`__


Installation
============

Clone the repository and create the conda environment:

.. code-block:: bash

   git clone https://github.com/soumyaroy799/SUIT_solar_workshops.git
   cd SUIT_solar_workshops
   conda env create -f environment.yml
   conda activate workshopenv
   jupyter lab

Python dependencies (``requirements.txt``):

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Package
     - Version
     - Used for
   * - ``sunpy``
     - latest
     - ``Map`` and ``MapSequence``, FITS I/O
   * - ``sunkit-image``
     - ``0.6.1``
     - Template-matching co-alignment
   * - ``matplotlib``
     - ``3.9.2``
     - Plotting and interactive ROI selection
   * - ``ipympl``, ``ipywidgets``
     - ``0.9.5``, ``8.1.9``
     - Interactive figures in Colab
   * - ``jupyter``, ``jupyterlab``, ``ipython``
     - latest
     - Notebook environment

.. note::

   The notebooks must be run from inside the ``SUIT_solar_workshops``
   directory tree. The first cell walks up from the working directory until
   it finds a folder named ``SUIT_solar_workshops`` and adds it to
   ``sys.path``; it raises ``RuntimeError`` if none is found. In Colab, the
   cell clones the repository instead.


Workshop setup
==============

Both notebooks start with:

.. code-block:: python

   from workshop_setup import setup_workshop

   WORKSHOP_DIR, DATA_DIR, DATA_LCURVE_DIR = setup_workshop(ROOT)

.. py:function:: setup_workshop(root, workshop_name="USO_Vikram_2026_Oct")

   Prepare the environment and make sure the workshop data is on disk.

   :param pathlib.Path root: Path to the ``SUIT_solar_workshops`` checkout.
   :param str workshop_name: Workshop folder under ``workshops/``.
   :returns: ``(workshop_dir, data_dir, data_lcurve_dir)``
   :rtype: tuple of pathlib.Path

   In order, the function:

   1. In Colab only, installs ``requirements.txt`` plus ``ipympl`` and
      ``ipywidgets``.
   2. Selects an interactive Matplotlib backend: ``%matplotlib qt`` locally,
      ``%matplotlib widget`` in Colab.
   3. Downloads and extracts ``data.zip`` into ``data/`` if
      ``SUTNB01.fits`` or ``ROI_SUT_NB01.fits`` is missing.
   4. Downloads and extracts ``data_lcurve.zip`` into ``data_lcurve/`` if
      that folder has no FITS files.

   Existing data is never downloaded again.

.. important::

   ROI selection in both notebooks is done by clicking on a figure, so an
   **interactive Matplotlib backend is required**. With a static backend
   (for example ``inline``) the click handlers never fire and no template
   can be made.


Data layout
===========

.. code-block:: text

   workshops/USO_Vikram_2026_Oct/
   ├── data/                 # used by coalignment.ipynb
   │   ├── ROI_SUT_NB01.fits … ROI_SUT_NB08.fits
   │   ├── SUTNB01.fits      … SUTNB08.fits
   │   └── SUTBB01.fits      … SUTBB03.fits
   ├── data_lcurve/          # used by lcurve.ipynb
   │   ├── nb01/  *NB01.fits
   │   ├── …
   │   └── nb08/  *NB08.fits
   ├── cache/                # created by coalignment.ipynb
   └── notebooks/

.. list-table:: Contents of ``data/``
   :header-rows: 1
   :widths: 30 20 50

   * - Files
     - Size (px)
     - Description
   * - ``ROI_SUT_NB01–08.fits``
     - 704 × 704
     - Region-of-interest images of a sunspot in the eight narrow-band
       filters, taken 2023-12-06 between 08:56 and 08:57 UT.
   * - ``SUTNB01–08.fits``
     - 4096 × 4096
     - Full-disk images in the narrow-band filters, 2023-12-06.
   * - ``SUTBB01–03.fits``
     - 4096 × 4096
     - Full-disk images in the broad-band filters, 2023-12-06.

``data_lcurve/`` holds 51 time-ordered ROI frames (704 × 704 px) per
narrow-band filter, 408 FITS files in total (about 780 MB), covering a
flare on 2024-02-22 between about 21:59 and 23:00 UT.

.. tip::

   FITS, ZIP and pickle files are listed in the repository's
   ``.gitignore``, so data is never committed. ``setup_workshop`` fetches it
   on first run.

For the SUIT instrument, its filters and its observing modes, see
`Tripathi et al. (2025) <https://link.springer.com/article/10.1007/s11207-025-02423-1>`_.
