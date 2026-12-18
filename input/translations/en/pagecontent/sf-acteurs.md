The table below summarizes the actors involved in the export of a portability archive:

{% sql {
  "query" : "
    SELECT
      Title,
      Purpose,
      Description,
      Web
    FROM Resources
    WHERE Type = 'ActorDefinition'
    ORDER BY Purpose
  ",
  "class" : "lines",
  "columns" : [
    {
      "title" : "Actor", "type" : "link", "source" : "Title", "target" : "Web" },
    {
      "title" : "Actor type", "type" : "markdown", "source" : "Purpose" },
    {
      "title" : "Description", "type" : "markdown", "source" : "Description" }
    
  ]
} %}
