# VACOS_P1_1
This repository corresponds to the first step of the first phase of the VACOS project, that is, the second line 
of the first research objective - building the VACOS workflow. 
The first step is to test how bayesian multinomial regression works to model sparse data with three levels of responses.
The test is based upon the sub-dataset used in Jason's Relativizer paper but zooming into the non-subject subset.
The reason to such a choice-making is that relative clauses of subjects only allow ''which and 'that' relativizers, 
while only non-subject relativizers include three responses: which, that and zero. 
The sub-dataset contains 5287 observations.
We only focus on the 9 language internal predictors, derived from the 'complexity theory'. This is due to the fact that
VACOS models the (dis)similarities of lects as proportional to the (dis)similarities of probabilistic grammars of a language across the lects at issue.
Probabilistic grammars here narrows down to the language internal effects. 
But how about language external factors, such as stylistic factors? are they also internalized as language users' grammar?
I think yes, as long as our focus are the other lects, such as varieties and time periods. 
That is to say, language users also internalize probabilistic language use at different occassions, varieties and time periods. When we model variety differences, register could be counted as a part of probabilistic grammars. 