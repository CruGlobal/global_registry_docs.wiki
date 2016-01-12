<div id="documentationPage">

    <h1>What is the Global Registry (in a nutshell)?</h1>

    <p>The global-registry is a specialised data-warehouse designed to store information about our ministry and staff. Information about our ministry is currently stored numerous isolated systems. By integrating with Global Registry:</p>

    <ul>
        <li>You can let other systems know useful information about people in your database.</li>
        <li>Your systems can learn additional information about the people in your database, from other campus crusade systems.</li>
        <li>we will have one central place where we can get a complete picture of our ministry - allowing leaders to better lead with information.</li>
    </ul>




    <h1>Accessing the API</h1>
    <p>
        All interaction with the global regestry is accomplished via its RESTful api: <code>https://api.global-registry.org</code> </p>

    <div>    You will need to obtain an access token before you can interact with these services. This token must be passed with every call (either as a query string parameter or an authorization bearer). 
    You can also use this access token on this site, which allows you to interact with entity_types, relaitonship_types and measurement_types.
    </div>
<h2>Core Concepts in Global Registry</h2>
<div class="well">
   



        <div class="row bs-downloads" style="margin-bottom: 20px;">
            <div class="col-sm-4">
                <h3>Entities</h3>
                <p>Information about our people and ministries is stored within a nested entity model. Entities are the most central objects in Global Registry. If you are trying to figure out how to get your data into Global Registry - this is the place to start. </p>
                <a href="/Home/Documentation?title=Entities" class="btn btn-default" role="button">Learn more»</a>
            </div>
            <div class="col-sm-4">
                <h3 id="download-source">Relationships</h3>
                <p>Entities can be related to other entities using relationships. Simple parent-child entities can be modeled using child entities (like person &lt;--&gt; email_address). But if the related entity is a root entity (like person-person or person-ministry) a relationship should be used.</p>
                <a href="/Home/Documentation?title=Relationships" class="btn btn-default" role="button">Learn more»</a>
            </div>
            <div class="col-sm-4">
                <h3 id="download-sass">Measurements</h3>
                <p>Measurements are regular metrics/measurements about entites. Most measurements are related to a person or ministry and are recorded on a monthly basis.</p>
                <a href="/Home/Documentation?title=Measurements" class="btn btn-default" role="button">Learn more»</a>
            </div>
        </div>
        <div class="row bs-downloads" style="margin-bottom: 20px;">
            <div class="col-sm-4">
                <h3 id="download-source">Systems</h3>
                <p>All systems that interact with the Global Registry must first register and obtain an API key. This allows the Global Registry to understand where its data came from.</p>
                <a href="/Home/Documentation?title=Systems" class="btn btn-default" role="button">Learn more»</a>
            </div>
            <div class="col-sm-4">
                <h3 id="download-bootstrap">Filters</h3>
                <p>You can search the Global Registry for specific records using filters  - which  are passed as query string parameters.</p>
                <a href="/Home/Documentation?title=Filters" class="btn btn-default" role="button">Learn more»</a>
            </div>
          

        </div>
  
    </div>
</div>