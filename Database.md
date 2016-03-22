### Database Version & Initialisation 
CrowdControl requires MySQL 5.7, a script which will initialise the schema `crowdcontrol` is located under `/src/main/resources/db.sql`.

### Overview
The following EER-Diagram illustrates the grand design of the schema.
([link](images/db.png))
[[images/db.png]]

### Details
This documentation won't cover all the details, but more the concepts and ideas which guided the design of the schema.
(Since this is reality and we all know open-source projects some details can change e.g. adding of columns etc).

#### Experiment
The experiment-table is the core of our project. Every Experiments has exactly one entry in the Experiment-Table and the primary key of the Experiment-Table is used to identify Experiments. While most of the entries are nullable, this is only valid for the draft state. In the published state all the entries except answer_type must be set.
`answer_type` is a special column, when set the worker have to submit links pointing to a resource with the mime-type answer_type. When answer_type is null, it means the worker don't submit a link, but text. Also null can be:
 * `template`
 * `template-data`
 * `description_raw`  

the template-placeholders combined with the description raw (if set) generate the description. This is specified in the template package.
For every associated Platform exists an entry in `Experiments_Platform`. Each platform has an mode and an status, the mode and the status are not supposed to be overridden, but appended where the last entry for each platform is the valid one. This makes it possible to reconstruct the history of an experiment in the os.
([link](images/db_experiment.png))
[[images/db_experiment.png]]

#### Answer/Rating
Each Answer/Rating has to have an existing Reservations. These will be created in the Worker-Service and distributed to the worker-uis. After the end of one session they will normally get deleted, but they time out after 2 hours and get collected in the database-maintainer in the object-service. Bot answer and rating have the `quality` column, but the answer has an additional `quality_assured`. It will only be set when it is assured that the quality will stay above/below the `result_threshold`. It is used in the Worker-Service to not assign any more ratings to answers guaranteed to be of not desired quality.  
([link](images/db_answer_rating.png))
[[images/db_answer_rating.png]]

#### Algorithms
Each Algorithm has 3 Tables: The `Algorithm_<Type>` table where general information about the algorithm is stored. Then the `Algorithm_<Type>_Param`, specifying the needed parameters of the algorithm (theses are not optional) and finally the `Chosen_<Type>_Param` which holds the values for the parameters per experiment.
([link](images/algorithms.png.png))
[[images/algorithms.png]]