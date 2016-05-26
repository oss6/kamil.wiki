Just to share unminified production code, and perhaps, to give some boost or reason to live for the awesome kamil script:

Github hosted libs used:

 * crel - to manipulate DOM
 * BALA - to select elements
 * evento (a gist) - fire code upon events
 * and many more libs and functions with references and source links in comments

All the code can be found here:
https://github.com/englishextra/englishextra.github.io/tree/master/libs (for js files loaded in production and unminified versions for developement)

And here:
https://github.com/englishextra/englishextra.github.io/tree/master/cdn (for dynamically loaded thirdparty libs)

To see what the code is doing find pages with search boxes here https://englishextra.github.io/

This amateur code does the following using kamil autocomplete:

 * shows suggestions based on json [{"label":"blabla","link":"path to some page"}]
 * limits output of suggestions
 * truncates suggestion text
 * suggests and fixes en/ru keyboard layout typos

The main trick here is that another UL (suggesting keyboard layout typo fixed input string) with `kamil-autocomplete` class is created and shown when the original UL with the same class is hidden because there no matches with json data. When there is kamil autocomplete suggestion - the twin UL is hidden.

This had to be done because by simply appending LI's to original UL doesn't allow to bind you custom events on LI's click.
```
/*!
 * init Kamil autocomplete
 * github.com/oss6/kamil
 */
("undefined" !== typeof earlyDeviceSize && "small" === earlyDeviceSize) || evento.add(window, "load", function () {
	var d = document,
	b = BALA.one("body") || "",
	search_form = BALA.one("#search_form") || "",
	text_id = "text",
	text = BALA.one("#" + text_id) || "",
	_ul_id = "kamil-typo-autocomplete",
	_ul_class = "kamil-autocomplete",
	kamil_js_src = "/cdn/kamil/0.1.1/js/kamil.min.js",
	/* search_json_src = "/libs/contents/json/suggest.json"; */
	search_json_src = "/libs/contents/json/search.json";
	if (search_form && text) {
		/*!
		 * clear input on form submit
		 */
		evento.add(search_form, "submit", function () {
			text.value = "";
		});
		/*!
		 * Call to function with anonymous callback
		 */
		loadJSON(search_json_src, function (response) {
			/*!
			 * Do Something with the response e.g.
			 * jsonresponse = JSON.parse(response);
			 * Assuming json data is wrapped in square brackets as Drew suggests
			 * console.log(jsonresponse[0].name);
			 * alert(response);
			 */
			/* alert(response); */
			var jpr = JSON.parse(response);
			scriptIsLoaded(kamil_js_src) || loadJS(kamil_js_src, function () {
				var ac = new Kamil("#" + text_id, {
						source : jpr,
						minChars : 2
					});
				/*!
				 * create typo suggestion list
				 */
				/* var _ul = d.createElement("ul");
				_ul.setAttribute("id", _ul_id);
				_ul.setAttribute("class", _ul_class);
				_ul.setAttribute("style", "display:none;"); */
				var _ul = crel("ul", {
						"class" : _ul_class,
						"id" : _ul_id,
						"style" : "display:none;"
					});
				/* var _li = d.createElement("li");
				_li.setAttribute("style", "display:none;"); */
				var _li = crel("li", {
						"style" : "display:none;"
					});
				/* _ul.appendChild(_li); */
				crel(_ul, crel(_li));
				_ul.appendAfter(text);
				/*!
				 * show suggestions
				 */
				ac.renderMenu = function (ul, items) {
					var i,
					l = items.length;
					/*!
					 * limit output
					 */
					for (i = 0; i < l; i++) {
						if (i < 10) {
							this._renderItemData(ul, items[i], i);
						}
					}
					/*!
					 * truncate text
					 */
					var lis = BALA("li", ul);
					for (i = 0; i < lis.length; i++) {
						var t = lis[i].firstChild.textContent || "",
						n = document.createTextNode(truncString(t, 26));
						lis[i].replaceChild(n, lis[i].firstChild);
						crel(lis[i], {
							title : "" + t
						});
					}
					/*!
					 * fix typo - non latin characters found
					 * stackoverflow.com/questions/2550951/what-regular-expression-do-i-need-to-check-for-some-non-latin-characters
					 */
					while (l < 1) {
						var v = text.value;
						if (/[^\u0000-\u007f]/.test(v)) {
							v = fixEnRuTypo(v, "ru", "en");
						} else {
							v = fixEnRuTypo(v, "en", "ru");
						}
						/* _ul.setAttribute("style","display:block;"); */
						crel(_ul, {
							"style" : "display:block;"
						});
						/* _li.setAttribute("style","display:block;"); */
						crel(_li, {
							"style" : "display:block;"
						});
						removeChildElements(_li);
						/* _li.appendChild(d.createTextNode(v));
						_li.setAttribute("onclick",'(function(a,b,c){c&&(c.value="' + v + '")&&c.focus();b&&b.setAttribute("style","display:none;"),a&&a.setAttribute("style","display:none;");}(this,document.getElementById("' + _ul_id + '")||"",document.getElementById("' + text_id + '")||""));'); */
						crel(_li, {
							"onclick" : '(function(a,b,c){c&&(c.value="' + v + '")&&c.focus();b&&b.setAttribute("style","display:none;"),a&&a.setAttribute("style","display:none;");}(this,document.getElementById("' + _ul_id + '")||"",document.getElementById("' + text_id + '")||""));'
						}, "" + v);
						if (v.match(/^\s*$/)) {
							crel(_ul, {
								"style" : "display:none;"
							});
							crel(_li, {
								"style" : "display:none;"
							});
						}
						evento.add(text, "input", function () {
							if (text.value.length < 3 || text.value.match(/^\s*$/)) {
								crel(_ul, {
									"style" : "display:none;"
								});
								crel(_li, {
									"style" : "display:none;"
								});
							}
						});
						l++;
					};
				};
				/*!
				 * use built in word label as search key in JSON file
				 * [{"link":"/","label":"some text to match"},
				 * {"link":"/pages/contents.html","label":"some text to match"}]
				 */
				ac.on("kamilselect", function (e) {
					var p = e.item.link || "";
					if (p) {
						setImmediate(function () {
							e.inputElement.value = "";
							d.location.href = p;
						});
					}
				});
				/*!
				 * use built in word label as search key in JSON file
				 * ["some text to match",
				 * "some text to match"]
				 */
				/* ac.on("kamilselect", function (e) {
				search_form.submit(),
				setImmediate(function () {
				e.inputElement.value = "";
				});
				}); */
			});
		});
	}
});
```
