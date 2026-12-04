**[McJones]**  [History of John Backus's functional programming project](https://softwarepreservation.computerhistory.org/FP/)

**Excerpt from the text:** \
[Backus1981a] took up the lambda style (e.g., LISP [McCarthy1960] and Landin's ISWIM [Landin1964]): "In general, we suggest that the FP style offers a framework in which one can perceive and reason about program structures, truths, and transformations at a higher level of generality than that presently available for reasoning about lambda style programs." He acknowledged that using lambda abstraction one can define all of the FP program forming operations and "an infinity of others," but argued that this power would lead to undisciplined use and concluded: "Therefore perhaps it is time to begin designing a new generation of functional languages, languages that emphasize function level structure and function level reasoning." \
**[DE]**: \
[Backus1981a] griff den Lambda-Stil auf (z. B. LISP [McCarthy1960] und Landins ISWIM [Landin1964]): „Wir sind der Ansicht, dass der FP-Stil einen Rahmen bietet, in dem man Programmstrukturen, Wahrheiten und Transformationen auf einer höheren Abstraktionsebene betrachten und analysieren kann, als dies derzeit für Programme im Lambda-Stil möglich ist.“ Er räumte zwar ein, dass sich mittels Lambda-Abstraktion sämtliche FP-Programmkonstruktionsoperationen – sowie „unendlich viele weitere“ – definieren lassen, argumentierte jedoch, dass diese Mächtigkeit zu einem undisziplinierten Gebrauch führen würde. Er schloss daraus: „Vielleicht ist es daher an der Zeit, mit dem Entwurf einer neuen Generation funktionaler Sprachen zu beginnen – Sprachen, die den Schwerpunkt auf die Struktur und die Analyse auf Funktionsebene legen.“   (Im Sinne der Algebra der Programme)
##


## ![pointfrip](https://raw.githubusercontent.com/metazip/pointfrip/main/pflogo.png)
**pointfree interpreter with instance variables and classes, in lazarus**
 
![screenshot](https://raw.githubusercontent.com/metazip/pointfrip/main/tahomapointfrip.png)
  
  
**Function-level Programming** like [FP](https://dl.acm.org/doi/pdf/10.1145/359576.359579) from John Backus

    ip ≡ (+ \) ° (* aa) ° trans ° ee
    eq0  ≡ id=0
    sub1 ≡ id-1
    fact ≡ eq0 → 1; id*fact°sub1

for example: generation of numbers with iota

    iota == [1]°((ispos°[0])->*(pred°[0]),([0],[1]),)°id,(),
    iota ° 10
    --> (1 ; 2 ; 3 ; 4 ; 5 ; 6 ; 7 ; 8 ; 9 ; 10 ;)

possibility to work with tables/instance-variables like in [trivia](https://esolangs.org/wiki/FP_trivia)

    (#beta & #alpha & #gamma & #delta & "US") ° (delta:="K") ° '("A" alpha "B" beta "C" gamma)
    --> "BACKUS"

defining classes and using objects

    constr == .. { object
                   [head] == head ° pop
                   [tail] == tail dip
                   [comma] == (top°[0]) obj [1],pop°[0]
                   [reverse] == reverse dip  // method
                 }
    --> ( )
    
    reverse ° (constr :: A;B;C;)             // reverse == [reverse] fn ...
    --> (constr :: C ; B ; A ;)

side-effects used in [installer.exe](https://github.com/metazip/pointfrip/tree/main/installer)

    ((#draco loadtext)°(draco:=corepath & "drache.pf") eff 'io)>>(it showinfo)>>(#draco run)>>()

[meta](https://github.com/metazip/pointfrip/blob/main/infix-metacomposition-rule.pdf)-programming: you can also create your own combining forms like in Backus FFP [m-rule](https://metacomposition-rule.github.io/)

    quoteit == top°term
    
    (a quoteit)
    --> a
    
    twice == (top°term) app (top°term) app arg
    
    ((id+1) twice) ° 5
    --> 7
    
    while == ((top°term) app arg)->(term app (pop°term) app arg);arg
    
    head°((isprop°tail) while tail) ° (a;b;c;d;e;)
    --> e

WHERE Clause with Instance Variables

    sumtrisqinc == ( #sum app (([1] app [0]) aa0)
                   ° (#co app #inc app it) ee #square )
          where (  sum == + \
                   co == id,id,id,
                   square == id*id
                   inc == id+1  )
    
    sumtrisqinc°10
    --> 363

**Duplicate definitions** with identical code are not flagged as errors.

Limited **API** support: **httpget** and **parsejson** for reading APIs. (Version-20240701)

[Example](https://github.com/metazip/pointfrip/blob/main/backus-fp/progopedia-drache.png) \
[Reference.pdf](https://github.com/metazip/pointfrip/blob/main/examples/documents/reference.pdf) \
[Quickinfo.pdf](https://github.com/metazip/pointfrip/blob/main/examples/documents/quickinfo.pdf) \
[Website](https://pointfree-interpreter.github.io/)

### [Getting Startet ...](https://github.com/metazip/pointfrip/blob/main/Getting%20Started.md)


##
\
![heise Download](https://www.heise.de/software/icons/download_logo1.png)\
Virus checked with 40 virus scanners from heise.de\
If you like pointfrip you can [download](https://www.heise.de/download/product/fp-trivia) and use it.



##
### [Can you write any function in point-free notation?](https://www.reddit.com/r/haskell/comments/o4zyz5/can_you_write_any_function_in_pointfree_notation/)
![friedbrice](https://raw.githubusercontent.com/metazip/pointfrip/main/backus-fp/friedbrice24.png)


This is a Red language: [Closed applicative languages](http://dirkgerrits.com/publications/john-backus.pdf#section.8)

