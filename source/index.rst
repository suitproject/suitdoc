:html_theme.sidebar_secondary.remove: true

===============
SUIT Data Guide
===============

.. figure:: _static/suit_filters.jpg
   :alt: The Sun imaged by SUIT in all 11 filters, from NB01 at 2140 Å to
         BB03 at 3400 Å
   :width: 100%

   The Sun in all 11 SUIT filters. Courtesy of SUIT/Aditya-L1.

**Find, download and analyse data from the Solar Ultraviolet Imaging
Telescope on board ISRO's Aditya-L1.**

This guide is for anyone starting out with SUIT data. It shows how to see
what SUIT has observed, how to get the images from the ISSDC archive, and
how to carry out common analyses in Python with SunPy.


Where to start
==============

.. rubric:: 1. See what SUIT has observed

.. grid:: 1 1 3 3
   :gutter: 3

   .. grid-item-card:: :octicon:`sun;1.2em` Latest observation
      :link: https://suit.iucaa.in/suitdaily

      The most recent full-disk images in every filter, updated daily.

   .. grid-item-card:: :octicon:`video;1.2em` Daily movies
      :link: https://suit.iucaa.in/data/moviehome/

      A movie of each day's observations. Made from raw images, so use
      them for browsing, not for science.

   .. grid-item-card:: :octicon:`list-unordered;1.2em` Observation log
      :link: https://suit.iucaa.in/roi-catalogue

      Search by date for RoI observations and their parameters, preview
      the RoI and full-disk images, and download the full planning log.

.. rubric:: 2. Get the data

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: :octicon:`search;1.2em` Find and download data on PRADAN
      :link: pradan_portal
      :link-type: doc

      Step-by-step guide to searching the SUIT archive by time, filter,
      RoI or flare, and downloading Level-1 or Level-2 files.

   .. grid-item-card:: :octicon:`file;1.2em` Data user manual
      :link: https://github.com/suitproject/suit-alpps-helper/blob/main/pradan-user-manual.pdf

      Describes the SUIT data products and how to access, read and use
      them. Read it before you start working with SUIT data.

.. rubric:: 3. Analyse the data

Hands-on tutorials from the SUIT workshops, with sample data. Start with
the setup, then do the co-alignment tutorial before the light-curve one.

.. grid:: 1 1 3 3
   :gutter: 3

   .. grid-item-card:: :octicon:`tools;1.2em` Setup
      :link: analysis_setup
      :link-type: doc

      Install the Python environment and get the workshop sample data.

   .. grid-item-card:: :octicon:`stack;1.2em` Tutorial 1: Co-alignment
      :link: coalignment
      :link-type: doc

      Align SUIT images in different filters. RoI images can have WCS
      errors, so co-align them before any analysis.

   .. grid-item-card:: :octicon:`graph;1.2em` Tutorial 2: Light curves
      :link: lightcurves
      :link-type: doc

      Build multi-filter light curves of the X6.3 flare of
      22 February 2024.

The tutorials can also be downloaded as zip files with README instructions
(`co-alignment <https://suit.iucaa.in/data/tutorials/coalignment-tutorial.zip>`__,
`light curves <https://suit.iucaa.in/data/tutorials/lightcurve-tutorial.zip>`__),
or run from the
`workshop notebooks on GitHub <https://github.com/soumyaroy799/SUIT_solar_workshops>`__.

.. rubric:: 4. Read the key papers

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: The instrument
      :link: https://doi.org/10.1007/s11207-025-02423-1

      Tripathi et al. (2025), *The Solar Ultraviolet Imaging Telescope on
      Board Aditya-L1*, Solar Physics 300, 30.

   .. grid-item-card:: Test and calibration
      :link: https://doi.org/10.1007/s11207-025-02468-2

      Sarkar et al. (2025), *Test and Calibration of the Solar Ultraviolet
      Imaging Telescope (SUIT) on Board Aditya-L1*, Solar Physics 300, 60.

   .. grid-item-card:: Flare observations
      :link: https://doi.org/10.3847/2041-8213/adb0be

      Roy et al. (2025), *Near- and Mid-ultraviolet Observations of X-6.3
      Flare on 2024 February 22 Recorded by SUIT*, ApJL 981, L19. The
      flare used in Tutorial 2.

   .. grid-item-card:: On-board flare detection
      :link: https://doi.org/10.1007/s11207-023-02108-7

      Varma et al. (2023), *The Solar Ultra-Violet Imaging Telescope (SUIT)
      Onboard Intelligence for Flare Observations*, Solar Physics 298, 16.

More in the `SUIT publication list <https://suit.iucaa.in/publications>`_.
Papers using SUIT data must cite Tripathi et al. (2025) and Sarkar et al.
(2025); see :ref:`citing-suit`.


About SUIT
==========

The **Solar Ultraviolet Imaging Telescope (SUIT)** is one of the four
remote-sensing payloads on Aditya-L1, India's first space mission dedicated
to the Sun. It images the Sun in the near ultraviolet, between 200 and
400 nm, with 11 filters that probe different heights of the solar
atmosphere, from the photosphere up through the chromosphere. SUIT takes
both full-disk images and high-cadence Region-of-Interest (RoI) images.

From its orbit around the first Lagrange point, SUIT watches the Sun
continuously, without the day–night and eclipse gaps of Earth-based
observatories. An on-board flare detection system finds flares, locates
them on the disk, and adjusts the exposure to avoid saturating the
detector.

.. grid:: 2 3 3 3
   :gutter: 2
   :class-container: sd-text-center

   .. grid-item-card::

      **200–400 nm**

      Wavelength range

   .. grid-item-card::

      **11 filters**

      8 narrow-band, 3 broad-band

   .. grid-item-card::

      **0.7″ / pixel**

      Plate scale

   .. grid-item-card::

      **4k × 4k CCD**

      12 µm pixels, cooled to −55 °C

   .. grid-item-card::

      **1.5 R☉**

      Field of view

   .. grid-item-card::

      **4–40 s**

      Cadence, depending on mode

The telescope is an off-axis Ritchey–Chrétien design with a 140 mm primary
mirror. A thermal filter at the entrance blocks light outside the
200–400 nm band, and two filter wheels with eight slots each hold the
science filters.


Filters
-------

.. list-table::
   :header-rows: 1
   :widths: 15 20 30 35

   * - Filter
     - Wavelength (Å)
     - Feature
     - Type
   * - NB01
     - 2140
     - Continuum
     - Narrow-band
   * - NB02
     - 2767
     - Continuum
     - Narrow-band
   * - NB03
     - 2796
     - Mg II k
     - Narrow-band
   * - NB04
     - 2803
     - Mg II h
     - Narrow-band
   * - NB05
     - 2832
     - Continuum
     - Narrow-band
   * - NB06
     - 3000
     - Continuum
     - Narrow-band
   * - NB07
     - 3880
     - CN band
     - Narrow-band
   * - NB08
     - 3968.5
     - Ca II H
     - Narrow-band
   * - BB01
     - 2200
     - Herzberg continuum
     - Broad-band
   * - BB02
     - 2770
     - Hartley band
     - Broad-band
   * - BB03
     - 3400
     - Huggins band
     - Broad-band


Science with SUIT
-----------------

SUIT is built to study how the magnetised solar atmosphere couples from
the photosphere to the chromosphere, and the energetic events that happen
there. The science goals of the SUIT team include:

* **Flares and eruptions:** energy distribution in the near UV during
  flares, flare condensations, and filament eruptions.
* **Sunspots and waves:** formation and evolution of sunspots at different
  heights, waves and oscillations, and their role in heating the
  chromosphere.
* **Filaments:** oscillations, instabilities and long-term evolution.
* **Chromospheric features:** Mg II and Ca II diagnostics, bright points,
  jets, network and plage.
* **Spectral irradiance:** for the first time, spatially resolved
  measurements of the Sun's spectral irradiance in the 200–400 nm range,
  which matters for understanding the Sun–climate connection.

See the full list on the `SUIT science goals page
<https://suit.iucaa.in/goals>`_.


The Aditya-L1 mission
---------------------

Aditya-L1 was launched by ISRO on a PSLV-XL from Sriharikota on
**2 September 2023**. After a cruise of about four months it entered a
halo orbit around the Sun–Earth L1 point, about 1.5 million km from Earth.
It carries seven payloads: four remote-sensing instruments (SUIT, VELC,
SoLEXS and HEL1OS) and three for in-situ measurements (ASPEX, PAPA and
MAG).

SUIT was built by a consortium led by the Inter-University Centre for
Astronomy and Astrophysics (IUCAA), Pune, with ISRO, the Centre of
Excellence in Space Sciences India (CESSI) at IISER Kolkata, the Indian
Institute of Astrophysics, the Manipal Centre for Natural Sciences, the Max
Planck Institute for Solar System Research, the Udaipur Solar Observatory
(PRL) and Tezpur University.


.. _citing-suit:

Using SUIT data
===============

Known issues
------------

.. warning::

   * Because the optical axes of VELC and SUIT are misaligned, the Sun sits
     towards a corner of the SUIT field of view. Images are distorted
     towards the south-western quadrant, so take care when analysing that
     region.
   * Some short-wavelength filters show dark spots or patches, caused by
     volatiles condensing on the CCD. A correction module is being
     developed.

Citing SUIT
-----------

SUIT images and movies are not copyrighted unless noted otherwise, and may
be used freely for non-commercial, scientific and educational purposes.
Credit images as **"Courtesy of SUIT/Aditya-L1."**

Any publication using SUIT data must cite:

* Tripathi, D., Ramaprakash, A. N., Padinhatteeri, S., et al. 2025, *The
  Solar Ultraviolet Imaging Telescope on Board Aditya-L1*, Solar Physics
  300, 30. https://doi.org/10.1007/s11207-025-02423-1
* Sarkar, J., Nived, V. N., Roy, S., et al. 2025, *Test and Calibration of
  the Solar Ultraviolet Imaging Telescope (SUIT) on Board Aditya-L1*, Solar
  Physics 300, 60. https://doi.org/10.1007/s11207-025-02468-2

and include this acknowledgement:

.. code-block:: text

   SUIT is built by a consortium led by the Inter-University Centre for
   Astronomy and Astrophysics (IUCAA), Pune, and supported by ISRO as part
   of the Aditya-L1 mission. The consortium comprises CESSI-IISER Kolkata
   (MoE), IIA, MAHE, MPS, USO/PRL, and Tezpur University. Aditya-L1 mission
   was conceived and realised with the help from all ISRO Centres and
   instruments were realised by the instrument PI Institutes in close
   collaboration with ISRO and many other national institutes - Indian
   Institute of Astrophysics (IIA); Inter University Centre of Astronomy
   and Astrophysics (IUCAA); Laboratory for Electro-optics System (LEOS) of
   ISRO; Physical Research Laboratory (PRL); U R Rao Satellite Centre of
   ISRO; Vikram Sarabhai Space Centre (VSSC) of ISRO.

Source: the `SUIT data page <https://suit.iucaa.in/node/235>`_. For
instrument details, news and the team, visit the
`SUIT website <https://suit.iucaa.in/>`_.


.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Getting the data

   pradan_portal

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Analysing the data

   analysis_setup
   coalignment
   lightcurves
