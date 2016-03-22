### Database Version & Initialisation 
CrowdControl requires MySQL 5.7, a script which will initialise the schema `crowdcontrol` is located under `/src/main/resources/db.sql`.

### Overview
The following EER-Diagram illustrates the grand design of the schema.
[[images/db.png]]

### Details
This documentation won't cover all the details, but more the concepts and ideas which guided the design of the schema.
(Since this is reality and we all know open-source projects some details can change e.g. adding of columns etc).

#### Experiment
The experiment-table is the core of our project. Every Experiments has exactly one entry in the Experiment-Table and the primary key of the Experiment-Table is used to identify Experiments. While most of the entries are nullable, this is only valid for the draft state. In the published state all the entries except answer_type must be set.
answer_type is a special column, when set the worker have to submit links pointing to a resource with the mime-type answer_type. When answer_type is null, it means the worker don't submit a link, but text.
[[images/db_experiment.png]]


