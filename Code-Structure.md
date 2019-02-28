# Guideline to Code Structure
## Major Components

* Activity
  * Android Activity
* Fragment
  * Android Fragment
* Service
  * Android Service/Intent Service
* ViewModel
  1. ViewModel is an interface/communication bridge between UI Component (Activity/Fragment) and UseCases.   
  2. ViewModel can talk to multiple UseCases. UI Component delegate user actions to ViewModel and Observer
* UseCase
* Repository
* Gateway
