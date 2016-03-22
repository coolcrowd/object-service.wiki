### Database Version & Initialisation 
CrowdControl requires MySQL 5.7. A script which will initialize the schema `crowdcontrol` is located at [`/src/main/resources/db.sql`](https://github.com/coolcrowd/object-service/blob/master/src/main/resources/db.sql).

### Overview
The following EER diagram illustrates the design of the schema.

[[[images/db.png]]](https://raw.githubusercontent.com/wiki/coolcrowd/object-service/images/db.png)

### Details
This documentation won't cover all the details, but more the concepts and ideas which guided the design of the schema.

#### Experiment
The experiment-table is the core of our project. Every experiment has exactly one entry in the `Experiment`-table and the primary key of the `Experiment`-table is used to identify experiments. While most of the entries are nullable, this is only valid for the draft state. In the published state all the entries except `answer_type` must be set.

`answer_type` is a special column. When set, the workers have to submit links pointing to a resource with the mime-type `answer_type`. When `answer_type` is `null`, it means the workers don't submit links, but text. Other nullable colums:
 * `template`
 * `template_data`
 * `description_raw`  

A template's placeholders combined with the raw description (if set) generate the description. This is specified in the template package.
For every associated platform, there exists an entry in `Experiments_Platform`. Each platform has a mode and a status, the mode and the status are not supposed to be overridden, but appended where the last entry for each platform is the valid one. This makes it possible to reconstruct the history of an experiment.

[[[images/db_experiment.png]]](https://raw.githubusercontent.com/wiki/coolcrowd/object-service/images/db_experiment.png)

#### Answer/Rating
Each answer/rating has to have an existing reservation. These will be created in the worker-service and distributed to the worker-ui. After the end of one session they will normally get deleted, but they time out after 2 hours and get collected in the database maintainer in the object-service. Bot answer and rating have the `quality` column, but the answer has an additional `quality_assured`. It will only be set when it is assured that the quality will stay above/below the `result_threshold`. It is used in the worker-service to not assign any more ratings to answers guaranteed to be of not desired quality.

[[[images/db_answer_rating.png]]](https://raw.githubusercontent.com/wiki/coolcrowd/object-service/images/db_answer_rating.png)

#### Algorithms
Each algorithm has three tables:
* The `Algorithm_<Type>` table where general information about the algorithm is stored.
* The `Algorithm_<Type>_Param`, specifying the needed parameters of the algorithm (theses are not optional) and * The `Chosen_<Type>_Param` which holds the values for the parameters per experiment.

[[[images/algorithms.png]]](https://raw.githubusercontent.com/wiki/coolcrowd/object-service/images/algorithms.png)