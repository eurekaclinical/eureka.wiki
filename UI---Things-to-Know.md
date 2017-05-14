This page will contain information on how to use the new tree component and remaining tasks for Eureka! UI.  


### Tree Component
<ul>
<li>There are two Tree components.  I had to create two different components, because the phenotypes are saved differently between Cohorts and Phenotypes.  Cohorts requires more properties to add and save a Phenotype, then adding and saving a user define Phenotype.  The tree used in Cohorts is a directive where the tree component used in the Pheotypes is not a directive, but reused code in the edit and create views.</li>
</ul>

### Tree Component Directive
<ul>
<li>Tree component one is a directive. To use the directive ```html
<h2>Example of code</h2>

<pre>
    <div class="container">
        <div class="block two first">
            <h2>Your title</h2>
            <div class="wrap">
            //Your content
            </div>
        </div>
    </div>
</pre>
```</li>
</ul>