This page will contain information on how to use the new tree component and remaining tasks for Eureka! UI.  


### Tree Component
<ul>
<li>There are two Tree components.  I had to create two different components, because the phenotypes are saved differently between Cohorts and Phenotypes.  Cohorts requires more properties to add and save a Phenotype, then adding and saving a user define Phenotype.  The tree used in Cohorts is a directive where the tree component used in the Pheotypes is not a directive, but reused code in the edit and create views.</li>
</ul>

### Tree Component Directive
<ul>
<li>Tree component one is a directive. To use the directive  </li>
<code>&lt;tree-component current-memeber-list="newCohort.memberList"&gt;&lt;/tree-component&gt;</code> 
<li>You will need to pass a value to current-member-list.  The value will need to be an array(newCohort.memberList is an array).  The memberList value is an array that binds to the tree component.
  The variable will hold the items added to the tree or removed from the tree.</li>
<li>Tree component one is a directive. To use the directive  </li>