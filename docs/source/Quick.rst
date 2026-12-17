######################
Quick use of PecubeGUI
######################

--------------------------------

.. _QuickPecube:

| This page provides a quick overview on how to provide paramater values to run Pecube models. More details about tools provided with PecubeGUI are presented in :doc:`Usage`.

.. rst-class:: section-header

Create a new Pecube project
***************************

| To create and run a new Pecube project, go to *New input file* or press *Crtl+N* (*3*, see :doc:`introduction`), a window pops up and ask to provide the name of the new project (Figure *2*). The name of the project *must be* 5 letters length. After clicking the “Ok” button (Figure *2*), a set of tabs pops up and gives access to all the Pecube input parameters to set up a Pecube model run.
  
.. figure:: ../images/New_Project.png
  :scale: 60
  :align: center

  *Figure 2. Enter a new project name. This window shows up when clicking on the "New input file" action.*


| The window should look like the Figure *3*. On the top left, all the active Pecube projects loaded into the interface can be accessed via a dropdown list, allowing navigation through their respective parameters. The right part of the interface is dedicated to extra tabs for extra input parameters described in :doc:`Usage`.

.. figure:: ../images/MainWindow.png
  :align: center

  *Figure 3. Tab to set up the input parameters for Pecube. The name of the active Pecube project can be checked on the top left (here: ‘PeGUI’)*
  
  
| The input parameters are gathered into categories similar to what is found in the Pecube’s user guide. Parameters are sorted in *8* categories: *Topography*, *Time evolution*, *Thermal*, *Data*, *Tectonic*, *Isostasy*, *Inversion*, and *Output*. For more details on the meaning of each input parameter, please refer to the Pecube’s user guide (in docs/ directory in the Pecube package). However, a short description of each parameter is accessible by simply flying the mouse cursor over a parameter label. After one second a text appears and describes the parameter.


.. rst-class:: section-header

Provide input parameters
************************

Topography tab
--------------

==================================


| When providing the project name, the first tab that shows the "Topography" parameters (Figure 3) appears automatically. The input parameters and their default values are displayed, and can be edit by the user. To edit a parameter value, simply click on the text box, and write a value. 
| PecubeGUI offers the possibility to simply load topographic file(s), and more details can be found in :doc:`Usage`.
|
| When loading a synthetic topography, the latitude and longitude can be set to zero. However, the stepping distance in x (Δlon) and y (Δlat) need to be provided. For simplicity, one can provide the values in km and then click on ‘Convert to lat/long’ button (Figure 3). This will automatically convert the values to longitude and latitude distances that can be read by Pecube. Finally, the provided topography can be visualized by clicking on “Show topography” (Figure 3). A new tab appears on the right-hand side of the interface (Figure 4), where the topography is shown and its time evolution as provided in the :ref:`Time-evolution-tab` can be visualized. For this, simply grab and drag the slide bar in “Set time evolution” (Figure 4).

.. _Time-evolution-tab:

Time evolution tab
--------------------

==================================

| In this tab (Figure 4), all the parameters that control the time evolution of the Pecube model can be provided. In PecubeGUI, the time evolution parameters (cf. “time_topo”,” amplification”, “offset”, and “output”) can be provided by filling in the table or by copying/pasting values from an excel file to the table. The number of rows in the table automatically updates to the value written in the parameter “ntime” (Figure 4). The reference elevation from which to scale the input topographic relief can also be set.

.. figure:: ../images/Time_Evolution.png
    :scale: 30
    :align: center

    *Figure 4. "Time evolution" tab where to provide parameters related to the time evolution of the topography.*

| The default value for each parameter is also automatically provided. 

.. _Thermal-tab:

Thermal tab
-------------------

==================================

| The :ref:`Thermal-tab` gather all the parameters to set up the thermal properties of the crust and the atmosphere. In PecubeGUI, the user can check for the 1D steady-state geotherm associated to the provided thermal parameter values by simply clicking on "Show Geotherm" (see :doc:`Usage` for more details). 

Tectonic tab
-------------------

==================================

| This tab is related to the “Tectonic parameters” in the Pecube user guide. At the top of the tab a dropdown list allows to choose between three options:

* no uplift: compute the effect of topographic change only on thermal field 
* bloc uplift: vertical rock advection of each nodes of the domain
* faulting: rock advection along fault(s) planes

| According to the option chosen, different parts of the tab are accessible. For a bloc uplift, the magnitude of the uplift rate at each corner of the model domain (i.e., bottom left, bottom right, top left, and top right) can be set up. The uplift history is defined by the number of step (i.e., 'nstep') and each timing and uplift rate are setup in the table below. 
|
| When faulting is chosen, the button *set faults* is enabled. Clicking this button opens a window in which the fault(s) geometry can be defined. The number of faults ('nfaults'), the number of geometry points defining each fault ('npoints'), and the coordinates of the two points that define the strike of the faults (see Pecube's documentation for more details) need to be provided. Then, the geometry of the fault(s) is set up by setting the position and depth of each geometry point relative to the position of the strike of the fault. 

.. note::
  (1) To define the type of fault, we keep on the convention described in the Pecube's documentation. A thrust fault is defined with a negative velocity, while a normal fault is defined with a positive velocity (i.e., 'velo' in the table).
  (2) The order to which the geometry points of the fault(s) are provided matters. The convention is that the fault geometry is defined to the right-hand side of the strike of the fault (see Pecube's documentation for more details)

.. figure:: ../images/Tectonic_tab.png
  :scale: 30
  :align: center
  
  *Figure 5. "Tectonic" tab where to provide parameters related to the kinematic of rock uplift.*


.. _Data-tab:

Data tab
-------------------

==================================

| This tab enables setting up the thermochronometers to predict. The first part (i.e., “Compute ages”) allows three options:

*	*none*: Pecube will not predict thermochronological ages
*	*for all nodes*: Pecube will predict thermochronological ages for all surface nodes of the Pecube model.
*	*sample specific*: Pecube will predict thermochronological ages only at specific sample locations provided by the user. For this option to work, a folder name for the data need to be provided. PecubeGUI will write observations in some files that will be used by each routine that predicts thermochronological data. This has to be done in the *Data tab* in the “Data folder” text box.

| Fore more details on how to provide parameters to predict ages at specific locations, see :doc:`Usage`.

| The remaining tabs do not need detailed descriptions. Simply fill the text boxes with your new values. The details for each input parameters can be found in the Pecube user guide, and short descriptions can be seen when flying the mouse cursor over the label of each parameter.


.. rst-class:: section-header

Run a Pecube model
******************

| To run a Pecube model, simply click on “Run Pecube” above the tabs (Figure 5). A new window pops up. According to your *Preferences* (cf. ‘2’, Figure 1) the latter will only show a progress bar of the Pecube run or additional information are provided if the console is enabled. When the console is allowed to be shown, the state of the run is written within it. At the end of the Pecube run, this window displays ‘Pecube run is finished!’. Clicking on the ‘Ok’ button close the console window.

.. note::
  When several projects are opened, the consoles are gathered in a single window to have a quick overview of all the running simulations.
