# XPOS and FEATS

## OPEN CLASS  

### NOUN, ADJ, PROPN
_komenco:_
* NOUN - N
* ADJ - A
* PROPN - P  

_fino:_  
* SN -- nominativa singulara (Number=Sing|Case=Nom)
* SA -- akuzativa singulara (Number=Sing|Case=Acc)
* PN -- nominativa plurala (Number=Plur|Case=Nom)
* PA -- akuzativa plurala (Number=Plur|Case=Acc)
* SD -- lativa singulara (Number=Sing|Case=Lat)
* PD -- lativa plurala (Number=Plur|Case=Lat)


PROPN FEAT NameType
* Geo (lando)  
* Prs (persona nomo)  
* Giv (nomo)  
* Pat (patra nomo)  
* Sur (familia nomo)  
* Nat (nacia nomo)   
* Com (kompanio aux organizo)
* Pro (produkto)
* Oth (Alia)

### VERB
VIN -- Infinitivo (VerbForm=Inf)  
VIM -- Imperativo (Mood=Imp)  
VKN -- Konditivo (Mood=Cnd)  
VPR -- Indikativa nuna formo (Mood=Ind|Tense=Pres)  
VPS -- Indikativa pasinta formo (Mood=Ind|Tense=Past)  
VFT -- Indikativa futura formo (Mood=Ind|Tense=Fut)  

-ant, -ont, -int vortoj: havas (Voice=Act), and Tense = (Pres|Fut|Past)
-at, -ot, -it vortoj: havas (Voice=Pass), and Tense = (Pres|Fut|Past)

### ADV
Adverboj estas simple ADV. (Sed ekzistas AdvType, kiu estas uzebla).  

## CLOSED CLASS

### NUM  
NumForm
* Word (unu, du, tri)  
* Digit (1, 2, 3)  
* Combi (digitoj plus vorto)  
* Roman (I, II, III)  

NumType (aplikebla al DET, ADJ, ADV)  
* Card (unu, du, tri)
* Ord (unua, dua, tria -- ADJ)
* Mult (duoble, trioble k.t.p. -- ADV)
* Frac (duono, triono k.t.p. -- NOUN, ADJ)

### PRON, DET
Person:
* 0 (oni)
* 1 (mi, ni)
* 2 (vi, ci)
* 3 (li, sxi, gxi, ili)

Poss:Yes (por mi+a, aux mi+es)  

PronType:
* Prs (personal aux possesive pronomoj)
* Art (por la)
* Int (interrogativoj -- kiuj, kiaj)
* Rel (relativoj -- Int, sed kiel relativo)
* Dem (demonstrativaj -- tiuj, tiaj, k.t.p.)
* Tot (kolektivaj pronomoj -- cxiuj, cxiaj k.t.p.)
* Neg (negativaj pronomoj -- neniuj, neniaj k.t.p.)
* Ind (indefinitaj pronomoj -- iuj, iaj k.t.p)

Reflex:Yes (pos si, siaj)

## MISC


Ne forgesu "Foreign=Yes", "Typo=Yes"