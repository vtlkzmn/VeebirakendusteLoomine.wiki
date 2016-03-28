Teema vaates on võimalik AJAX-iga laadida postitused juurde.

ourAwesomeScripts.js sisaldab fetchPosts() funktsiooni, mis laadib uut posti
lehesse XMLHTTPRequest päringu kasutades, kui kerida lehe alumise osasse (ning oodata 1-2sek).

Selleks et ei olnud mingi vastukäigu https ning http vahel on vaja testida http connectionis.
