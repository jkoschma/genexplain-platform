# Editing and creating JS scripts

User-specific scripts in JavaScript (JS) can be added directly into the
platform, and immediately executed. They can be combined with pre-existing
analyses and can be part of the workflows; existing codes in workflows can be
edited.

## Creating new JS scripts

For writing a new JS script, go to any of your data folder, right click on the folder wand choose (![](new_images/js_scripts/js_scripts1.png)) from the menu. After pressing a new tab “New script.js” opens in the Workspace. You can write your script and save it for later execution or incorporation into your workflow.

![](new_images/js_scripts/js_scripts2.png)

## Executing JS scripts

To execute a JS code directly, click the “Script” tab in the Operation Field.
Simply write or copy and paste your script code in the box. To run the script,
press the button [Execute].

![](new_images/js_scripts/js_scripts3.png)

After pressing [Execute] the new tab “Script log” opens in the Workspace. Here
you can find information about the success and the output of the script.

<!--![](media/cd5c7fb814e51846960f3a5c02f9d6a0.png)-->

To familiarize yourself with the handling of JavaScript, you may use the
following example script:

<http://platform.genexplain.com/bioumlweb/#de=data/Examples/Scripts/Data/mergeTables.js>

## Editing JS scripts in workflows

To edit a JavaScript code in an existing workflow, you have to open the workflow
in Edit mode and copy it in your data folder. An example is given by the
following workflow:

<http://platform.genexplain.com/bioumlweb/#de=analyses/Workflows/GTRD/Analyze%20promoters%20%28GTRD%29>

To change the JavaScript code, the gray **ScriptBox** must be clicked in the
workflow overview (1), whereupon the **Script source** appears in the “Workflow”
tab of the Operation field (2). Press the button [ ... ] to open the
**JavaScript editor** (3). In this window, the code can now be changed directly.
The confirmation of the editing is done using the [Ok] button.

![](new_images/js_scripts/js_scripts4.png)

## Inserting JS scripts in workflows

To insert a script in an existing or self-created workflow, press the “Analysis
–script” button (![](new_images/js_scripts/js_scripts5.png)) in the toolbar. After clicking on button [...] of the **Script source**, the **JavaScript editor** opens. The script can be inserted.

![](new_images/js_scripts/js_scripts6.png)

## HTML reports in workflows

The interactive HTML reports that many workflows create (see [HTML reports of workflows](Workflow_reports.md)) are produced by a JS script. In these workflows, the last step is a script box named **Create HTML report**. It loads one of four report generator scripts from the folder

<https://platform.genexplain.com/bioumlweb/#de=data/Examples/Scripts/Data/Workflow%20reports>

- *DE report generator.js* for differential expression results,
- *Enrichment report generator.js* for mapping to ontologies and gene set enrichment analysis,
- *Upstream analysis report generator.js* for enriched motifs, transcription factors and master regulators,
- *CMA report generator.js* for composite modules.

At the top of the script box, a small configuration object (`cfg`) passes the paths of the results folder, the input data and the result tables of the workflow to the generator, together with the name and title of the report. The path of the report itself is defined by a workflow variable named **HTML report** (for example `$Results folder$/DE report.html`). The variable is of the type *Data element (auto-open)*, which makes the report open automatically when the workflow has finished.

To add a report to a copy of a workflow that you have changed, keep the **Create HTML report** box and make sure that it is still connected to the result tables it reads, so that it runs after them. If you add or rename result tables, adjust the paths in the `cfg` object. To add a report to your own workflow, you can copy the box from a workflow that produces a similar kind of results and adapt the `cfg` object in the same way.
