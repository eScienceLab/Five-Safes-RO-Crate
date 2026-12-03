# Five Safes RO-Crate terms

The proposed namespace is `https://w3id.org/5s-crate/terms#`. 


## Terms

A finding should use one outcome term. Term IRIs should be written as JSON-LD `@id` references, for example `{"@id": "https://w3id.org/5s-crate/terms#Pass"}`. 

| Fragment | Meaning | Use |
| --- | --- | --- |
| <a id="outcomes"></a>`outcomes` | The set of `Pass`, `Fail` and `NeedsReview`. | `DefinedTermSet` |
| <a id="Pass"></a>`Pass` | The output met every criterion applied. | `additionalType` on a finding |
| <a id="Fail"></a>`Fail` | The output failed at least one criterion applied. | `additionalType` on a finding |
| <a id="NeedsReview"></a>`NeedsReview` | The check needed human judgement or referred the output for review. | `additionalType` on a finding |
| <a id="StatisticalOutputCheck"></a>`StatisticalOutputCheck` | Assessment of statistical outputs for disclosure risk before release from a TRE. | `additionalType` on an `AssessAction` |
| <a id="TrainedModelOutputCheck"></a>`TrainedModelOutputCheck` | Assessment of trained models for disclosure risk before release from a TRE. | `additionalType` on an `AssessAction` |
| <a id="MembershipInference"></a>`MembershipInference` | Risk of inferring whether a person’s record was used to train a model. | Model disclosure risk |
| <a id="AttributeInference"></a>`AttributeInference` | Risk of inferring a sensitive attribute of a person whose data was used to train the model. | Model disclosure risk |

