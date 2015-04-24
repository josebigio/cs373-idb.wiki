##Implementation of POSGres Full Text Search
###The Engine - A brief tutorial
The engine for our website's search is based on the capabilities of the POSGres full text search.  The premise behind this methodology is to take a set of search terms, break them into lexemes, and compare them to a set of all lexemes contained within a row of our table. 

Here, lexemes represent sterilized syllables of a word.  Queries are turned into lexemes through the method __to_tsvector('args')__, breaking down a query into the essential components necessary to compare it to other tests.  Looking at the following example,

    SELECT to_tsvector('I am Inigo Montoya. You killed my father. Prepare to die.');

Outputs a lexeme list of:

                           to_tsvector                          
    ---------------------------------------------------------------
    'die':11 'father':8 'inigo':3 'kill':6 'montoya':4 'prepar':9

The lexeme stripping process seeks to isolate the "subject" section of words will stripping unessential accents, tenses, and relations from a statement and then assigning each lexeme a relative weighting in the sentence.  Consider this line of code.

    SELECT to_tsvector('These words are phased out: to, am, the, he, she');

Which gives an output of: 

        to_tsvector     
    --------------------
     'phase':4 'word':2

Should you desire all tenses, pronouns, or other relational items to remain, it is necessary to declare the 'simple' argument in the __to_tsvector()__ like so

    SELECT to_tsvector('simple', 'Unless I use the simple argument: to, am, the, he, she');

Which returns a lexeme list of

                                           to_tsvector                                        
    -------------------------------------------------------------------------------------------
     'am':8 'argument':6 'he':10 'i':2 'she':11 'simple':5 'the':4,9 'to':7 'unless':1 'use':3

That still includes the previously removed lexemes.  Queries formed from this language take the following form, using the @@ to apply the result of __to_tsquery__:

    SELECT to_tsvector('I am Inigo Montoya. You killed my father. Prepare to die.') @@ to_tsquery('die');
    SELECT to_tsvector('I am Inigo Montoya. You killed my father. Prepare to die.') @@ to_tsquery('Improbable');

Applying the __to_tsquery__ breaks the argument into lexemes and searches the tsvector for matching lexemes.  In this case, the previous coding statement creates returns the following output.

     ?column? 
    ----------
     t
    (1 row)

     ?column? 
    ----------
     f
    (1 row)

Using these methodologies introduces another structure for queries.  The previous queries returned a boolean value.  Returning an actual row requires a table reference with selected columns, as well as a concatenated string referred to as a "document".  The structure of this query follows a general form of:

    select column1, column2 from (SELECT column1, column2, VARCHAR as document from elements) p_search
    WHERE p_search.document @@ ts_query(args);

A real application to our elemental table looks like

    SELECT atomic_number, symbol, element FROM (SELECT atomic_number, symbol, element,
    to_tsvector(CAST(atomic_number AS VARCHAR))
    || to_tsvector(symbol)
    || to_tsvector(element) as document from elements) p_search
    WHERE p_search.document @@ to_tsquery('Silver');

giving an output of

     atomic_number | symbol | element 
    ---------------+--------+---------
                47 | Ag     | Silver

This represents a query that only returns one valid result.  Organization of multiple results requires the use of the __setweight()__ function which assigns a relative weighting based on a character argument.

    setweight(<item>, <A,B,C,D>)

The four levels represent the weight given to that particular set of lexemes, decreasing in weighting from A -> D.  Weighting gains importance when multi-part queries become more common.  PosgreSQL requires that queries with several items be concatenated together by ors (|) and  ands (&).  This functionality also includes a not (!) function, though this is not accessible to the user in our system.  

Applying the weighting system to our previous query in combination with a multi-part query, we can see the effects of an ordered system.

    SELECT atomic_number, symbol, element FROM (SELECT atomic_number, symbol, element,
    setweight(to_tsvector(CAST(atomic_number AS VARCHAR)), 'A')
    || setweight(to_tsvector(symbol), 'B')
    || setweight(to_tsvector(element), 'C') as document from elements) p_search
    WHERE p_search.document @@ to_tsquery('1 | Ag | Titanium')
    ORDER BY ts_rank(p_search.document, to_tsquery('1 | Ag | Titanium')) DESC;

With an output of

     atomic_number | symbol | element  
    ---------------+--------+----------
                 1 | H      | Hydrogen
                47 | Ag     | Silver
                22 | Ti     | Titanium

A final note needs to be made about the presence of null values and the need to cast non-string values.  Because of the limitations of SQLs concatenation process, all items in a series of || must be a string.  Inclusion of a non-string argument will cause an immediate error and the presence of a null value reduces the whole concatenation to null, thus removing the document entry for that item.  

Avoiding non-string values is simply solved using a cast.  SQL does this through the following statement:

   CAST(<args> AS VARCHAR)

Doing so will take the argument and reduce it to a string representation.  Handling null values is slightly more complex, involving the methods __coalesce()__ and __stragg()__ working in concert.  Any column item that has the possibility of being null must be surrounded by these values like so:

   coalesce((stragg(<arg>, " "), "")

Here, the stragg() function replaces any null argument with a space character.  Coalesce adds an "" to turn the character into a string.

###Sample Query from the actual engine

Given that our tables carry upwards of 20 items, the search query that serves as the heart of our search system has a large document section.  The central query has the following structure:

		SELECT atomic_number, symbol, element, period_number, column_number, phase, most_stable_crystal, type, ionic_radius, electronegativity, first_ionization_potential, density, melting_point_k,
		boiling_point_k, isotopes, year_of_discovery, specific_heat_capacity, electron_configuration, discoverer, description 
		FROM (SELECT atomic_number, symbol, element, period_number, column_number, phase, most_stable_crystal, type, ionic_radius, electronegativity, first_ionization_potential, density, melting_point_k,
		boiling_point_k, isotopes, year_of_discovery, specific_heat_capacity, electron_configuration, discoverer, description,
		    setweight(to_tsvector(CAST(atomic_number AS VARCHAR)),'A') || 
		    setweight(to_tsvector(element), 'A' )|| 
		    setweight(to_tsvector('simple', symbol), 'A')||
		    setweight(to_tsvector(CAST(period_number AS VARCHAR)), 'D') || 
		    setweight(to_tsvector(CAST(column_number AS VARCHAR)), 'D') || 
		    setweight(to_tsvector(coalesce(string_agg(CAST(phase AS VARCHAR), ' '),'')), 'C') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(most_stable_crystal AS VARCHAR), ' '), '')),'C') ||
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(type AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(ionic_radius AS VARCHAR), ' '), '')), 'D') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(atomic_radius AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(electronegativity AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(first_ionization_potential AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector(coalesce(string_agg(CAST(density AS VARCHAR), ' '), '')), 'C') ||
		    setweight(to_tsvector('simple', coalesce(string_agg(CAST(melting_point_k AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple', coalesce(string_agg(CAST(boiling_point_k AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple', coalesce(string_agg(CAST(isotopes AS VARCHAR), ' '), '')), 'C') || 
		    setweight(to_tsvector('simple', coalesce(string_agg(CAST(year_of_discovery AS VARCHAR), ' '), '')), 'B') || 
		    setweight(to_tsvector('simple', coalesce(string_agg(CAST(specific_heat_capacity AS VARCHAR), ' '), '')), 'B') || 
		    setweight(to_tsvector('simple',coalesce(string_agg(CAST(electron_configuration AS VARCHAR), ' '), '')), 'C') ||
		    setweight(to_tsvector('simple', coalesce(string_agg(discoverer, ' '), '')), 'A') ||
		    setweight(to_tsvector(description), 'B')
		    as document from elements
		group by atomic_number) p
		WHERE p.document @@ to_tsquery('german')
		ORDER BY ts_rank(p.document, to_tsquery('german')) DESC;

The congregation of all these values into a single document allows for effective searching of all items for an element including wording found in the description, which is the primary purpose of the search function as all elements, groups and periods are easily accessible from the main page of the website.




##Front end implementation of Search

Front end template for search can be found at app/templates/search.html

The layout of the page extends layout.html and uses jinja2 to dynamically list search results. 
In app/views.py file, we have perform_search method that makes the full-text search query (discussed above) and returns list of tuples; table rows that are returned by the query are represented by those tuples.  