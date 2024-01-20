# Class models

```mermaid
classDiagram

JobApplication <|-- JobDescription
JobApplication <|-- Interview
JobApplication <|-- PointOfContact
JobApplication <|-- SupportingDocument
JobApplication <|-- JobOffer

JobApplication : -uuid id
JobApplication : -uuid employer_id
JobApplication : +String title
JobApplication : +Enum status

JobApplication: +dummy_function()


class JobDescription{
 -uuid id
 -uuid job_application_id
 +String description
 +int min_salary
 +dummy_function2()
}
class Interview{
 -uuid id
 -uuid job_application_id

}
class PointOfContact{
 -uuid id
 -uuid job_application_id

}
class SupportingDocument{
 -uuid id
 -uuid job_application_id

}
class JobOffer{
 -uuid id
 -uuid job_application_id
}
```