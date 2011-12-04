Files and what they do in query-wrangler.
    
    / - root directory  
    /data.defaults.inc: Default data for Fields and Filters hooks
    /data.hooks.inc: Initialization of Wordpress hooks
    /pages.inc:  Function for displaying pages - looks for 404 and compares REQUEST URI with existing page paths in the query_wrangler db  
    /query.inc: Functions for executing a query - organizes display data and arguments and builds the WP_Query  
    /query-wrangler.css: Admin interface css  
    /query-wrangler.php: Manages admin pages and includes other files 
    /README.txt:    WP.org processes this into the plugin's page on their website   
    /screenshot-1.png: Wordpress requires this to be in the root  
    /template-wrangler.inc:  Utility for drupal-like theme() function   
    /theme.inc: Theming/templating related functions - including pager  
    /upgrade.php: Plugin upgrading scripts
    /widget.query.php: WP class for creating a widget in the WP Widget system. The widget allows you to select which query of the type widget to show.   
    
    forms/ - All html forms    
    forms/form.query-create.inc: Create new query form  
    forms/form.query-edit.inc: Primary form for editing queries
    forms/form.query-field.inc: Single field on query-edit form  
    forms/form.query-field-sortable.inc: Drag and drop form for fields
    forms/form.query-filters.inc:  Forms for Filters   
    forms/form.query-filters-sortable.inc: Drag and drop form for filters
    forms/form.query-list.inc: WP class for admin table lists  
    
    images/ - Necessary admin images  
    images/handle2.png: Sorting handle for field reordering  
    images/white-grad.png: A WP admin image included for simplified css  
    
    js/ - All js  
    js/jquery.unserialize-form.js: jQ plugin for putting serialized form results back into the form.  Used to restore the backup form when a user clicks 'Cancel'  
    js/query-wrangler.js: Admin interface js for _form.query-edit.inc_  
    
    templates/ - All templates for themed queries  
    templates/admin-wrapper.php: Simple wrapper for admin pages
    templates/query-complete.php: Full - complete (Node - full)  
    templates/query-excerpt.php: Full - excerpt (Node - teaser)   
    templates/query-ordered_list.php: Fields - ol li  
    templates/query-table.php: Fields - table  
    templates/query-unformatted.php: Fields - divs  
    templates/query-unordered_list.php: Fields - ul li  
    templates/query-wrapper.php: Wrapper template includes themed header, content, pager & footer  

