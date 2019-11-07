(The example searches below to be used in conjunction with the exercise in [Session 6 Linked Open Data](DCH-Session-6-Linked-Open-Data).)

1. Show me all objects with a maximum height of 37cm:
<pre>
PREFIX nmo: &lt;http://nomisma.org/ontology#>

SELECT ?s
WHERE { ?s nmo:hasMaxHeight ?o .
    filter contains(?o, "(37)")
}
</pre>

2. Show me all objects dated 1CE or after:

<pre>
PREFIX nmo: &lt;http://nomisma.org/ontology#>

SELECT ?s ?sd 
WHERE {
     ?s nmo:hasStartDate ?sd .
filter( ?sd > "0000") .
}
</pre>

3. Show me all inscriptions that mention a person name:

<pre>
PREFIX epi: &lt;http://edh-www.adw.uni-heidelberg.de/edh/ontology#>

SELECT ?s ?p
WHERE {
     ?s epi:hasPerson ?p .
} 
</pre>

4. Show me all insciptions mentioning a person whose name includes "C." (Gaius):

<pre>
PREFIX epi: &lt;http://edh-www.adw.uni-heidelberg.de/edh/ontology#>
PREFIX foaf: &lt;http://xmlns.com/foaf/0.1/>

SELECT ?inscription ?person ?name
WHERE { ?inscription epi:hasPerson ?person .
     ?person foaf:name ?name . 
filter contains(?name, "C.")
} 
</pre>

2. Combined query: show me inscriptions mentioning people that are dated between 1-150 CE and are inscribed on statue bases:

<pre>
PREFIX nmo: &lt;http://nomisma.org/ontology#>
PREFIX epi: &lt;http://edh-www.adw.uni-heidelberg.de/edh/ontology#>

SELECT ?inscription ?person ?monument_type ?startDate ?endDate
WHERE { ?inscription epi:hasPerson ?person ;
      epi:representsTypeOfMonument
           &lt;http://edh-www.adw.uni-heidelberg.de/edh/type_of_monument/statue_base> ; 
      nmo:hasStartDate ?startDate ;
      nmo:hasEndDate ?endDate . 
filter (?startDate > "0000" && ?endDate &lt; "0150")
}
</pre>
