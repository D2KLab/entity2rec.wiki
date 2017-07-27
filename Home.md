# Workflow

An example of the workflow to run entity2rec on the Movielens dataset.

![entity2rec workflow](https://github.com/MultimediaSemantics/entity2rec/blob/master/pictures/entity2rec%20workflow.png)

## Data preparation
(1): `cut -f1,2 datasets/movielens/train.dat -d' ' > datasets/movielens/graphs/feedback.edgelist`

(2): It can be done manually if using local data or querying a SPARQL endpoint using the --sparql argument (only the first time, as it will download locally the files)

## Feature generation
(3) + (4): `python src/entity2rec.py --dataset movielens --train datasets/movielens/training.dat --test datasets/movielens/test.dat --run_all`

## Learning to Rank
(5): From ranking/ folder: `java -jar RankLib-2.1-patched.jar -train ../features/movielens/p1_q1/train.svm -ranker 6 -metric2t P@10 -tvs 0.9 -test ../features/movielens/p1_q1/test.svm -norm sum`