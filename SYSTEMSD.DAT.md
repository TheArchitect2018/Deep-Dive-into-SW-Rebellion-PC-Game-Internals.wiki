System Start Data.

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (11776): return "Abregado";
    (11777): return "Cathar";
    (11778): return "Da Soocha";
    (11779): return "Galpos II";
    (11780): return "Garban";
    (11781): return "Hefi";
    (11782): return "Hishyim";
    (11783): return "Intuci";
    (11784): return "Tieos";
    (11785): return "Ukio";
    (11792): return "Despayre";
    (11793): return "Fedje";
    (11794): return "Generis";
    (11795): return "Moltok";
    (11796): return "Nam'ta";
    (11797): return "Spefik";
    (11798): return "Tibrin";
    (11799): return "Togoria";
    (11800): return "Trammis";
    (11801): return "Zeffliffl";
    (11808): return "Akrit'tar";
    (11809): return "F'tral";
    (11810): return "Fwillsving";
    (11811): return "Ithor";
    (11812): return "Jerijador";
    (11813): return "Kessel";
    (11814): return "Kubindi";
    (11815): return "Morvogodine";
    (11816): return "Norval II";
    (11817): return "Skor II";
    (11824): return "Allyuen";
    (11825): return "Anoat";
    (11826): return "Bespin";
    (11827): return "Deyer";
    (11828): return "Gentes";
    (11829): return "Hoth";
    (11830): return "Lelmra";
    (11831): return "New Cov";
    (11832): return "Storthus";
    (11833): return "Tokmia";
    (11840): return "Commenor";
    (11841): return "Corellia";
    (11842): return "Corfai";
    (11843): return "Duros";
    (11844): return "Drall";
    (11845): return "Selonia";
    (11846): return "Talus";
    (11847): return "Tralus";
    (11848): return "Vagran";
    (11849): return "Xyquine";
    (11856): return "Balfron";
    (11857): return "Caprionril";
    (11858): return "Kamparas";
    (11859): return "Ketaris";
    (11860): return "Omwat";
    (11861): return "Pantolomin";
    (11862): return "Phorliss";
    (11863): return "Sarka";
    (11864): return "Tangrene";
    (11865): return "Wor Tandell";
    (11872): return "Algarian";
    (11873): return "Filve";
    (11874): return "Gamorr";
    (11875): return "Klatooine";
    (11876): return "Ord Mantell";
    (11877): return "Ord Pardon";
    (11878): return "Ord Trasi";
    (11879): return "Toprawa";
    (11880): return "Womrik";
    (11881): return "Zebitrope IV";
    (11888): return "Ando";
    (11889): return "Berchest";
    (11890): return "Bimmisaari";
    (11891): return "Carida";
    (11892): return "Delaya";
    (11893): return "Halowan";
    (11894): return "Mrisst";
    (11895): return "Obroa-skai";
    (11896): return "Palanhi";
    (11897): return "Ralltiir";
    (11904): return "Bilbringi";
    (11905): return "Byss";
    (11906): return "Charmath";
    (11907): return "Firro";
    (11908): return "Khomm";
    (11909): return "Kinyen";
    (11910): return "Phraetiss";
    (11911): return "Rishi";
    (11912): return "Taanab";
    (11913): return "Wistril";
    (11920): return "Altarrn";
    (11921): return "Arkania";
    (11922): return "Elrood";
    (11923): return "Fef";
    (11924): return "Fornax";
    (11925): return "Nentan";
    (11926): return "Sedri";
    (11927): return "Valrar";
    (11928): return "Vortex";
    (11929): return "Yag'Dhul";
    (12032): return "Azbian";
    (12033): return "Cardooine";
    (12034): return "Chrondre";
    (12035): return "Dar'Or";
    (12036): return "Douglas III";
    (12037): return "Engira";
    (12038): return "Jomark";
    (12039): return "Kiffex";
    (12040): return "Trogan";
    (12041): return "Waskiro";
    (12048): return "Culroon III";
    (12049): return "Davnar";
    (12050): return "Derra IV";
    (12051): return "Mindar";
    (12052): return "Munto Codru";
    (12053): return "Nal Hutta";
    (12054): return "Smarteel";
    (12055): return "Spuma";
    (12056): return "Vodran";
    (12057): return "Xa Fel";
    (12064): return "Anchoron";
    (12065): return "Chalcedon";
    (12066): return "Clak'dor VII";
    (12067): return "Cona";
    (12068): return "Dantooine";
    (12069): return "H'nemthe";
    (12070): return "Kabal";
    (12071): return "Oetrago";
    (12072): return "Triton";
    (12073): return "Urdur";
    (12080): return "Adega";
    (12081): return "Agrilat";
    (12082): return "Annaj";
    (12083): return "Basilisk";
    (12084): return "Endor";
    (12085): return "Gandolo IV";
    (12086): return "Hozrel XI";
    (12087): return "Khuiumin";
    (12088): return "Pzob";
    (12089): return "Vjun";
    (12096): return "Bakura";
    (12097): return "Chazwa";
    (12098): return "Daltar";
    (12099): return "Joiol";
    (12100): return "Lafra";
    (12101): return "Kimanan";
    (12102): return "Mantessa";
    (12103): return "Poderis";
    (12104): return "Ryloth";
    (12105): return "Tatooine";
    (12112): return "Amorris";
    (12113): return "Corstris";
    (12114): return "Dathomir";
    (12115): return "Kirrek";
    (12116): return "Pil Diller";
    (12117): return "Rafa";
    (12118): return "Selaggis";
    (12119): return "Thrakia";
    (12120): return "Varn";
    (12121): return "Vinsoth";
    (12128): return "Averam";
    (12129): return "Balmorra";
    (12130): return "Bortras";
    (12131): return "Chandrila";
    (12132): return "Corsin";
    (12133): return "Coruscant";
    (12134): return "Ghorman";
    (12135): return "Svivren";
    (12136): return "Uvena";
    (12137): return "Yaga Minor";
    (12144): return "Bothawui";
    (12145): return "Bpfassh";
    (12146): return "Mon Calamari";
    (12147): return "Denab";
    (12148): return "Kothlis";
    (12149): return "Orto";
    (12150): return "Praesitlyn";
    (12151): return "Sluis Van";
    (12152): return "Sullust";
    (12153): return "Umgul";
    (12160): return "Alk'lellish III";
    (12161): return "Boordii";
    (12162): return "Flax";
    (12163): return "Geedon V";
    (12164): return "Kashyyyk";
    (12165): return "Linuri";
    (12166): return "Qat Chrystac";
    (12167): return "Tierfon";
    (12168): return "Woostri";
    (12169): return "Yavin";
    (12176): return "Ambria";
    (12177): return "G'rho";
    (12178): return "Kirdo III";
    (12179): return "Neelgaimon";
    (12180): return "Norulac";
    (12181): return "Ruuria";
    (12182): return "Stic";
    (12183): return "Thanta Zilbra";
    (12184): return "Thila";
    (12185): return "Tund";
   }
};

fn make_id(u32 id, u32 type) {
   return (type << 24) | id;
};

fn descriptor(table_entry entry) {
   u32 value = make_id(entry.id, entry.type);
   return std::format("0x{:08x} id: {:d} type: {:d} ({:s})", value, entry.id, entry.type, get_text_name(entry.text_resid));
};

struct table_header {
    u32 magic;
    u32 entries;
    u32 current_type;
    u32 sibling_type;
};

struct table_contents {
    u32 sector_id;
    u32 picture_id;
    u32;
    u16 x;
    u16 y;
    u32;        
};

struct table_entry {
    u32 id;
    u32;
    u32 production;
    u32 next_production;
    u32 type;
    u16 text_resid;
    u16 text_dllid;
    table_contents;
} [[format("descriptor")]];

table_header header @ 0x00;
table_entry list[header.entries] @ (0x00 + sizeof(header));
```

### Summary
| Unique-ID    | Id   | Type | Description
|--------------|------|------|--------------------- 
| `0x92000064` | 100 | 146 | Abregado
| `0x92000065` | 101 | 146 | Cathar
| `0x92000066` | 102 | 146 | Da Soocha
| `0x92000067` | 103 | 146 | Galpos II
| `0x92000068` | 104 | 146 | Garban
| `0x92000069` | 105 | 146 | Hefi
| `0x9200006a` | 106 | 146 | Hishyim
| `0x9200006b` | 107 | 146 | Intuci
| `0x9200006c` | 108 | 146 | Tieos
| `0x9200006d` | 109 | 146 | Ukio
| `0x9200006e` | 110 | 146 | Despayre
| `0x9200006f` | 111 | 146 | Fedje
| `0x92000070` | 112 | 146 | Generis
| `0x92000071` | 113 | 146 | Moltok
| `0x92000072` | 114 | 146 | Nam'ta
| `0x92000073` | 115 | 146 | Spefik
| `0x92000074` | 116 | 146 | Tibrin
| `0x92000075` | 117 | 146 | Togoria
| `0x92000076` | 118 | 146 | Trammis
| `0x92000077` | 119 | 146 | Zeffliffl
| `0x92000082` | 130 | 146 | Allyuen
| `0x92000083` | 131 | 146 | Anoat
| `0x92000084` | 132 | 146 | Bespin
| `0x92000085` | 133 | 146 | Deyer
| `0x92000086` | 134 | 146 | Gentes
| `0x92000087` | 135 | 146 | Hoth
| `0x92000088` | 136 | 146 | Lelmra
| `0x92000089` | 137 | 146 | New Cov
| `0x9200008a` | 138 | 146 | Storthus
| `0x9200008b` | 139 | 146 | Tokmia
| `0x9000008c` | 140 | 144 | Commenor
| `0x9000008d` | 141 | 144 | Corellia
| `0x9000008e` | 142 | 144 | Corfai
| `0x9000008f` | 143 | 144 | Duros
| `0x90000090` | 144 | 144 | Drall
| `0x90000091` | 145 | 144 | Selonia
| `0x90000092` | 146 | 144 | Talus
| `0x90000093` | 147 | 144 | Tralus
| `0x90000094` | 148 | 144 | Vagran
| `0x90000095` | 149 | 144 | Xyquine
| `0x92000078` | 120 | 146 | Akrit'tar
| `0x92000079` | 121 | 146 | F'tral
| `0x9200007a` | 122 | 146 | Fwillsving
| `0x9200007b` | 123 | 146 | Ithor
| `0x9200007c` | 124 | 146 | Jerijador
| `0x9200007d` | 125 | 146 | Kessel
| `0x9200007e` | 126 | 146 | Kubindi
| `0x9200007f` | 127 | 146 | Morvogodine
| `0x92000080` | 128 | 146 | Norval II
| `0x92000081` | 129 | 146 | Skor II
| `0x90000096` | 150 | 144 | Balfron
| `0x90000097` | 151 | 144 | Caprionril
| `0x90000098` | 152 | 144 | Kamparas
| `0x90000099` | 153 | 144 | Ketaris
| `0x9000009a` | 154 | 144 | Omwat
| `0x9000009b` | 155 | 144 | Pantolomin
| `0x9000009c` | 156 | 144 | Phorliss
| `0x9000009d` | 157 | 144 | Sarka
| `0x9000009e` | 158 | 144 | Tangrene
| `0x9000009f` | 159 | 144 | Wor Tandell
| `0x920000a0` | 160 | 146 | Algarian
| `0x920000a1` | 161 | 146 | Filve
| `0x920000a2` | 162 | 146 | Gamorr
| `0x920000a3` | 163 | 146 | Klatooine
| `0x920000a4` | 164 | 146 | Ord Mantell
| `0x920000a5` | 165 | 146 | Ord Pardon
| `0x920000a6` | 166 | 146 | Ord Trasi
| `0x920000a7` | 167 | 146 | Toprawa
| `0x920000a8` | 168 | 146 | Womrik
| `0x920000a9` | 169 | 146 | Zebitrope IV
| `0x900000aa` | 170 | 144 | Ando
| `0x900000ab` | 171 | 144 | Berchest
| `0x900000ac` | 172 | 144 | Bimmisaari
| `0x900000ad` | 173 | 144 | Carida
| `0x900000ae` | 174 | 144 | Delaya
| `0x900000af` | 175 | 144 | Halowan
| `0x900000b0` | 176 | 144 | Mrisst
| `0x900000b1` | 177 | 144 | Obroa-skai
| `0x900000b2` | 178 | 144 | Palanhi
| `0x900000b3` | 179 | 144 | Ralltiir
| `0x900000b4` | 180 | 144 | Bilbringi
| `0x900000b5` | 181 | 144 | Byss
| `0x900000b6` | 182 | 144 | Charmath
| `0x900000b7` | 183 | 144 | Firro
| `0x900000b8` | 184 | 144 | Khomm
| `0x900000b9` | 185 | 144 | Kinyen
| `0x900000ba` | 186 | 144 | Phraetiss
| `0x900000bb` | 187 | 144 | Rishi
| `0x900000bc` | 188 | 144 | Taanab
| `0x900000bd` | 189 | 144 | Wistril
| `0x920000be` | 190 | 146 | Altarrn
| `0x920000bf` | 191 | 146 | Arkania
| `0x920000c0` | 192 | 146 | Elrood
| `0x920000c1` | 193 | 146 | Fef
| `0x920000c2` | 194 | 146 | Fornax
| `0x920000c3` | 195 | 146 | Nentan
| `0x920000c4` | 196 | 146 | Sedri
| `0x920000c5` | 197 | 146 | Valrar
| `0x920000c6` | 198 | 146 | Vortex
| `0x920000c7` | 199 | 146 | Yag'Dhul
| `0x920000c8` | 200 | 146 | Azbian
| `0x920000c9` | 201 | 146 | Cardooine
| `0x920000ca` | 202 | 146 | Chrondre
| `0x920000cb` | 203 | 146 | Dar'Or
| `0x920000cc` | 204 | 146 | Douglas III
| `0x920000cd` | 205 | 146 | Engira
| `0x920000ce` | 206 | 146 | Jomark
| `0x920000cf` | 207 | 146 | Kiffex
| `0x920000d0` | 208 | 146 | Trogan
| `0x920000d1` | 209 | 146 | Waskiro
| `0x920000d2` | 210 | 146 | Culroon III
| `0x920000d3` | 211 | 146 | Davnar
| `0x920000d4` | 212 | 146 | Derra IV
| `0x920000d5` | 213 | 146 | Mindar
| `0x920000d6` | 214 | 146 | Munto Codru
| `0x920000d7` | 215 | 146 | Nal Hutta
| `0x920000d8` | 216 | 146 | Smarteel
| `0x920000d9` | 217 | 146 | Spuma
| `0x920000da` | 218 | 146 | Vodran
| `0x920000db` | 219 | 146 | Xa Fel
| `0x920000dc` | 220 | 146 | Anchoron
| `0x920000dd` | 221 | 146 | Chalcedon
| `0x920000de` | 222 | 146 | Clak'dor VII
| `0x920000df` | 223 | 146 | Cona
| `0x920000e0` | 224 | 146 | Dantooine
| `0x920000e1` | 225 | 146 | H'nemthe
| `0x920000e2` | 226 | 146 | Kabal
| `0x920000e3` | 227 | 146 | Oetrago
| `0x920000e4` | 228 | 146 | Triton
| `0x920000e5` | 229 | 146 | Urdur
| `0x920000e6` | 230 | 146 | Adega
| `0x920000e7` | 231 | 146 | Agrilat
| `0x920000e8` | 232 | 146 | Annaj
| `0x920000e9` | 233 | 146 | Basilisk
| `0x920000ea` | 234 | 146 | Endor
| `0x920000eb` | 235 | 146 | Gandolo IV
| `0x920000ec` | 236 | 146 | Hozrel XI
| `0x920000ed` | 237 | 146 | Khuiumin
| `0x920000ee` | 238 | 146 | Pzob
| `0x920000ef` | 239 | 146 | Vjun
| `0x920000f0` | 240 | 146 | Bakura
| `0x920000f1` | 241 | 146 | Chazwa
| `0x920000f2` | 242 | 146 | Daltar
| `0x920000f3` | 243 | 146 | Joiol
| `0x920000f4` | 244 | 146 | Lafra
| `0x920000f5` | 245 | 146 | Kimanan
| `0x920000f6` | 246 | 146 | Mantessa
| `0x920000f7` | 247 | 146 | Poderis
| `0x920000f8` | 248 | 146 | Ryloth
| `0x920000f9` | 249 | 146 | Tatooine
| `0x920000fa` | 250 | 146 | Amorris
| `0x920000fb` | 251 | 146 | Corstris
| `0x920000fc` | 252 | 146 | Dathomir
| `0x920000fd` | 253 | 146 | Kirrek
| `0x920000fe` | 254 | 146 | Pil Diller
| `0x920000ff` | 255 | 146 | Rafa
| `0x92000100` | 256 | 146 | Selaggis
| `0x92000101` | 257 | 146 | Thrakia
| `0x92000102` | 258 | 146 | Varn
| `0x92000103` | 259 | 146 | Vinsoth
| `0x90000104` | 260 | 144 | Averam
| `0x90000105` | 261 | 144 | Balmorra
| `0x90000106` | 262 | 144 | Bortras
| `0x90000107` | 263 | 144 | Chandrila
| `0x90000108` | 264 | 144 | Corsin
| `0x90000109` | 265 | 144 | Coruscant
| `0x9000010a` | 266 | 144 | Ghorman
| `0x9000010b` | 267 | 144 | Svivren
| `0x9000010c` | 268 | 144 | Uvena
| `0x9000010d` | 269 | 144 | Yaga Minor
| `0x9000010e` | 270 | 144 | Bothawui
| `0x9000010f` | 271 | 144 | Bpfassh
| `0x90000110` | 272 | 144 | Mon Calamari
| `0x90000111` | 273 | 144 | Denab
| `0x90000112` | 274 | 144 | Kothlis
| `0x90000113` | 275 | 144 | Orto
| `0x90000114` | 276 | 144 | Praesitlyn
| `0x90000115` | 277 | 144 | Sluis Van
| `0x90000116` | 278 | 144 | Sullust
| `0x90000117` | 279 | 144 | Umgul
| `0x92000118` | 280 | 146 | Alk'lellish III
| `0x92000119` | 281 | 146 | Boordii
| `0x9200011a` | 282 | 146 | Flax
| `0x9200011b` | 283 | 146 | Geedon V
| `0x9200011c` | 284 | 146 | Kashyyyk
| `0x9200011d` | 285 | 146 | Linuri
| `0x9200011e` | 286 | 146 | Qat Chrystac
| `0x9200011f` | 287 | 146 | Tierfon
| `0x92000120` | 288 | 146 | Woostri
| `0x92000121` | 289 | 146 | Yavin
| `0x92000122` | 290 | 146 | Ambria
| `0x92000123` | 291 | 146 | G'rho
| `0x92000124` | 292 | 146 | Kirdo III
| `0x92000125` | 293 | 146 | Neelgaimon
| `0x92000126` | 294 | 146 | Norulac
| `0x92000127` | 295 | 146 | Ruuria
| `0x92000128` | 296 | 146 | Stic
| `0x92000129` | 297 | 146 | Thanta Zilbra
| `0x9200012a` | 298 | 146 | Thila
| `0x9200012b` | 299 | 146 | Tund

### Contents
```yaml
---
header: 
    magic: 1
    entries: 200
    current_type: 144
    sibling_type: 152
list: 
    - 
        id: 100
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11776
        text_dllid: 2
        table_contents @ 0x28: 
            sector_id: 20
            picture_id: 1
            u32 @ 0x30: 1
            x: 479
            y: 726
            u32 @ 0x38: 0
    - 
        id: 101
        u32 @ 0x40: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11777
        text_dllid: 2
        table_contents @ 0x54: 
            sector_id: 20
            picture_id: 2
            u32 @ 0x5C: 1
            x: 503
            y: 689
            u32 @ 0x64: 0
    - 
        id: 102
        u32 @ 0x6C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11778
        text_dllid: 2
        table_contents @ 0x80: 
            sector_id: 20
            picture_id: 7
            u32 @ 0x88: 1
            x: 515
            y: 651
            u32 @ 0x90: 0
    - 
        id: 103
        u32 @ 0x98: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11779
        text_dllid: 2
        table_contents @ 0xAC: 
            sector_id: 20
            picture_id: 8
            u32 @ 0xB4: 1
            x: 503
            y: 712
            u32 @ 0xBC: 0
    - 
        id: 104
        u32 @ 0xC4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11780
        text_dllid: 2
        table_contents @ 0xD8: 
            sector_id: 20
            picture_id: 3
            u32 @ 0xE0: 1
            x: 525
            y: 689
            u32 @ 0xE8: 0
    - 
        id: 105
        u32 @ 0xF0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11781
        text_dllid: 2
        table_contents @ 0x104: 
            sector_id: 20
            picture_id: 4
            u32 @ 0x10C: 1
            x: 476
            y: 698
            u32 @ 0x114: 0
    - 
        id: 106
        u32 @ 0x11C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11782
        text_dllid: 2
        table_contents @ 0x130: 
            sector_id: 20
            picture_id: 9
            u32 @ 0x138: 1
            x: 489
            y: 656
            u32 @ 0x140: 0
    - 
        id: 107
        u32 @ 0x148: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11783
        text_dllid: 2
        table_contents @ 0x15C: 
            sector_id: 20
            picture_id: 10
            u32 @ 0x164: 1
            x: 528
            y: 717
            u32 @ 0x16C: 0
    - 
        id: 108
        u32 @ 0x174: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11784
        text_dllid: 2
        table_contents @ 0x188: 
            sector_id: 20
            picture_id: 11
            u32 @ 0x190: 1
            x: 513
            y: 670
            u32 @ 0x198: 0
    - 
        id: 109
        u32 @ 0x1A0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11785
        text_dllid: 2
        table_contents @ 0x1B4: 
            sector_id: 20
            picture_id: 12
            u32 @ 0x1BC: 1
            x: 477
            y: 677
            u32 @ 0x1C4: 0
    - 
        id: 110
        u32 @ 0x1CC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11792
        text_dllid: 2
        table_contents @ 0x1E0: 
            sector_id: 21
            picture_id: 5
            u32 @ 0x1E8: 1
            x: 305
            y: 159
            u32 @ 0x1F0: 0
    - 
        id: 111
        u32 @ 0x1F8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11793
        text_dllid: 2
        table_contents @ 0x20C: 
            sector_id: 21
            picture_id: 13
            u32 @ 0x214: 1
            x: 331
            y: 110
            u32 @ 0x21C: 0
    - 
        id: 112
        u32 @ 0x224: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11794
        text_dllid: 2
        table_contents @ 0x238: 
            sector_id: 21
            picture_id: 11
            u32 @ 0x240: 1
            x: 331
            y: 143
            u32 @ 0x248: 0
    - 
        id: 113
        u32 @ 0x250: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11795
        text_dllid: 2
        table_contents @ 0x264: 
            sector_id: 21
            picture_id: 14
            u32 @ 0x26C: 1
            x: 285
            y: 134
            u32 @ 0x274: 0
    - 
        id: 114
        u32 @ 0x27C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11796
        text_dllid: 2
        table_contents @ 0x290: 
            sector_id: 21
            picture_id: 15
            u32 @ 0x298: 1
            x: 288
            y: 178
            u32 @ 0x2A0: 0
    - 
        id: 115
        u32 @ 0x2A8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11797
        text_dllid: 2
        table_contents @ 0x2BC: 
            sector_id: 21
            picture_id: 8
            u32 @ 0x2C4: 1
            x: 315
            y: 127
            u32 @ 0x2CC: 0
    - 
        id: 116
        u32 @ 0x2D4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11798
        text_dllid: 2
        table_contents @ 0x2E8: 
            sector_id: 21
            picture_id: 7
            u32 @ 0x2F0: 1
            x: 302
            y: 110
            u32 @ 0x2F8: 0
    - 
        id: 117
        u32 @ 0x300: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11799
        text_dllid: 2
        table_contents @ 0x314: 
            sector_id: 21
            picture_id: 11
            u32 @ 0x31C: 1
            x: 277
            y: 155
            u32 @ 0x324: 0
    - 
        id: 118
        u32 @ 0x32C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11800
        text_dllid: 2
        table_contents @ 0x340: 
            sector_id: 21
            picture_id: 6
            u32 @ 0x348: 1
            x: 312
            y: 180
            u32 @ 0x350: 0
    - 
        id: 119
        u32 @ 0x358: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11801
        text_dllid: 2
        table_contents @ 0x36C: 
            sector_id: 21
            picture_id: 7
            u32 @ 0x374: 1
            x: 282
            y: 103
            u32 @ 0x37C: 0
    - 
        id: 120
        u32 @ 0x384: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11808
        text_dllid: 2
        table_contents @ 0x398: 
            sector_id: 24
            picture_id: 8
            u32 @ 0x3A0: 1
            x: 385
            y: 138
            u32 @ 0x3A8: 0
    - 
        id: 121
        u32 @ 0x3B0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11809
        text_dllid: 2
        table_contents @ 0x3C4: 
            sector_id: 24
            picture_id: 7
            u32 @ 0x3CC: 1
            x: 432
            y: 209
            u32 @ 0x3D4: 0
    - 
        id: 122
        u32 @ 0x3DC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11810
        text_dllid: 2
        table_contents @ 0x3F0: 
            sector_id: 24
            picture_id: 1
            u32 @ 0x3F8: 1
            x: 432
            y: 138
            u32 @ 0x400: 0
    - 
        id: 123
        u32 @ 0x408: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11811
        text_dllid: 2
        table_contents @ 0x41C: 
            sector_id: 24
            picture_id: 13
            u32 @ 0x424: 1
            x: 407
            y: 162
            u32 @ 0x42C: 0
    - 
        id: 124
        u32 @ 0x434: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11812
        text_dllid: 2
        table_contents @ 0x448: 
            sector_id: 24
            picture_id: 2
            u32 @ 0x450: 1
            x: 437
            y: 180
            u32 @ 0x458: 0
    - 
        id: 125
        u32 @ 0x460: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11813
        text_dllid: 2
        table_contents @ 0x474: 
            sector_id: 24
            picture_id: 16
            u32 @ 0x47C: 1
            x: 386
            y: 169
            u32 @ 0x484: 0
    - 
        id: 126
        u32 @ 0x48C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11814
        text_dllid: 2
        table_contents @ 0x4A0: 
            sector_id: 24
            picture_id: 17
            u32 @ 0x4A8: 1
            x: 427
            y: 159
            u32 @ 0x4B0: 0
    - 
        id: 127
        u32 @ 0x4B8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11815
        text_dllid: 2
        table_contents @ 0x4CC: 
            sector_id: 24
            picture_id: 3
            u32 @ 0x4D4: 1
            x: 388
            y: 213
            u32 @ 0x4DC: 0
    - 
        id: 128
        u32 @ 0x4E4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11816
        text_dllid: 2
        table_contents @ 0x4F8: 
            sector_id: 24
            picture_id: 4
            u32 @ 0x500: 1
            x: 388
            y: 192
            u32 @ 0x508: 0
    - 
        id: 129
        u32 @ 0x510: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11817
        text_dllid: 2
        table_contents @ 0x524: 
            sector_id: 24
            picture_id: 18
            u32 @ 0x52C: 1
            x: 408
            y: 206
            u32 @ 0x534: 0
    - 
        id: 130
        u32 @ 0x53C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11824
        text_dllid: 2
        table_contents @ 0x550: 
            sector_id: 22
            picture_id: 9
            u32 @ 0x558: 1
            x: 137
            y: 476
            u32 @ 0x560: 0
    - 
        id: 131
        u32 @ 0x568: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11825
        text_dllid: 2
        table_contents @ 0x57C: 
            sector_id: 22
            picture_id: 13
            u32 @ 0x584: 1
            x: 186
            y: 436
            u32 @ 0x58C: 0
    - 
        id: 132
        u32 @ 0x594: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11826
        text_dllid: 2
        table_contents @ 0x5A8: 
            sector_id: 22
            picture_id: 15
            u32 @ 0x5B0: 1
            x: 179
            y: 466
            u32 @ 0x5B8: 0
    - 
        id: 133
        u32 @ 0x5C0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11827
        text_dllid: 2
        table_contents @ 0x5D4: 
            sector_id: 22
            picture_id: 7
            u32 @ 0x5DC: 1
            x: 167
            y: 445
            u32 @ 0x5E4: 0
    - 
        id: 134
        u32 @ 0x5EC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11828
        text_dllid: 2
        table_contents @ 0x600: 
            sector_id: 22
            picture_id: 14
            u32 @ 0x608: 1
            x: 142
            y: 452
            u32 @ 0x610: 0
    - 
        id: 135
        u32 @ 0x618: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11829
        text_dllid: 2
        table_contents @ 0x62C: 
            sector_id: 22
            picture_id: 18
            u32 @ 0x634: 1
            x: 160
            y: 476
            u32 @ 0x63C: 0
    - 
        id: 136
        u32 @ 0x644: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11830
        text_dllid: 2
        table_contents @ 0x658: 
            sector_id: 22
            picture_id: 19
            u32 @ 0x660: 1
            x: 137
            y: 424
            u32 @ 0x668: 0
    - 
        id: 137
        u32 @ 0x670: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11831
        text_dllid: 2
        table_contents @ 0x684: 
            sector_id: 22
            picture_id: 20
            u32 @ 0x68C: 1
            x: 182
            y: 487
            u32 @ 0x694: 0
    - 
        id: 138
        u32 @ 0x69C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11832
        text_dllid: 2
        table_contents @ 0x6B0: 
            sector_id: 22
            picture_id: 8
            u32 @ 0x6B8: 1
            x: 145
            y: 497
            u32 @ 0x6C0: 0
    - 
        id: 139
        u32 @ 0x6C8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11833
        text_dllid: 2
        table_contents @ 0x6DC: 
            sector_id: 22
            picture_id: 13
            u32 @ 0x6E4: 1
            x: 157
            y: 426
            u32 @ 0x6EC: 0
    - 
        id: 140
        u32 @ 0x6F4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11840
        text_dllid: 2
        table_contents @ 0x708: 
            sector_id: 23
            picture_id: 5
            u32 @ 0x710: 1
            x: 292
            y: 410
            u32 @ 0x718: 0
    - 
        id: 141
        u32 @ 0x720: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11841
        text_dllid: 2
        table_contents @ 0x734: 
            sector_id: 23
            picture_id: 6
            u32 @ 0x73C: 1
            x: 314
            y: 419
            u32 @ 0x744: 0
    - 
        id: 142
        u32 @ 0x74C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11842
        text_dllid: 2
        table_contents @ 0x760: 
            sector_id: 23
            picture_id: 1
            u32 @ 0x768: 1
            x: 270
            y: 466
            u32 @ 0x770: 0
    - 
        id: 143
        u32 @ 0x778: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11843
        text_dllid: 2
        table_contents @ 0x78C: 
            sector_id: 23
            picture_id: 2
            u32 @ 0x794: 1
            x: 304
            y: 450
            u32 @ 0x79C: 0
    - 
        id: 144
        u32 @ 0x7A4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11844
        text_dllid: 2
        table_contents @ 0x7B8: 
            sector_id: 23
            picture_id: 3
            u32 @ 0x7C0: 1
            x: 268
            y: 422
            u32 @ 0x7C8: 0
    - 
        id: 145
        u32 @ 0x7D0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11845
        text_dllid: 2
        table_contents @ 0x7E4: 
            sector_id: 23
            picture_id: 7
            u32 @ 0x7EC: 1
            x: 288
            y: 436
            u32 @ 0x7F4: 0
    - 
        id: 146
        u32 @ 0x7FC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11846
        text_dllid: 2
        table_contents @ 0x810: 
            sector_id: 23
            picture_id: 4
            u32 @ 0x818: 1
            x: 265
            y: 445
            u32 @ 0x820: 0
    - 
        id: 147
        u32 @ 0x828: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11847
        text_dllid: 2
        table_contents @ 0x83C: 
            sector_id: 23
            picture_id: 5
            u32 @ 0x844: 1
            x: 307
            y: 471
            u32 @ 0x84C: 0
    - 
        id: 148
        u32 @ 0x854: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11848
        text_dllid: 2
        table_contents @ 0x868: 
            sector_id: 23
            picture_id: 6
            u32 @ 0x870: 1
            x: 287
            y: 478
            u32 @ 0x878: 0
    - 
        id: 149
        u32 @ 0x880: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11849
        text_dllid: 2
        table_contents @ 0x894: 
            sector_id: 23
            picture_id: 1
            u32 @ 0x89C: 1
            x: 272
            y: 401
            u32 @ 0x8A4: 0
    - 
        id: 150
        u32 @ 0x8AC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11856
        text_dllid: 2
        table_contents @ 0x8C0: 
            sector_id: 25
            picture_id: 2
            u32 @ 0x8C8: 1
            x: 482
            y: 326
            u32 @ 0x8D0: 0
    - 
        id: 151
        u32 @ 0x8D8: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11857
        text_dllid: 2
        table_contents @ 0x8EC: 
            sector_id: 25
            picture_id: 3
            u32 @ 0x8F4: 1
            x: 526
            y: 337
            u32 @ 0x8FC: 0
    - 
        id: 152
        u32 @ 0x904: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11858
        text_dllid: 2
        table_contents @ 0x918: 
            sector_id: 25
            picture_id: 11
            u32 @ 0x920: 1
            x: 484
            y: 281
            u32 @ 0x928: 0
    - 
        id: 153
        u32 @ 0x930: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11859
        text_dllid: 2
        table_contents @ 0x944: 
            sector_id: 25
            picture_id: 4
            u32 @ 0x94C: 1
            x: 477
            y: 305
            u32 @ 0x954: 0
    - 
        id: 154
        u32 @ 0x95C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11860
        text_dllid: 2
        table_contents @ 0x970: 
            sector_id: 25
            picture_id: 11
            u32 @ 0x978: 1
            x: 506
            y: 326
            u32 @ 0x980: 0
    - 
        id: 155
        u32 @ 0x988: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11861
        text_dllid: 2
        table_contents @ 0x99C: 
            sector_id: 25
            picture_id: 5
            u32 @ 0x9A4: 1
            x: 506
            y: 260
            u32 @ 0x9AC: 0
    - 
        id: 156
        u32 @ 0x9B4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11862
        text_dllid: 2
        table_contents @ 0x9C8: 
            sector_id: 25
            picture_id: 6
            u32 @ 0x9D0: 1
            x: 479
            y: 262
            u32 @ 0x9D8: 0
    - 
        id: 157
        u32 @ 0x9E0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11863
        text_dllid: 2
        table_contents @ 0x9F4: 
            sector_id: 25
            picture_id: 1
            u32 @ 0x9FC: 1
            x: 528
            y: 293
            u32 @ 0xA04: 0
    - 
        id: 158
        u32 @ 0xA0C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11864
        text_dllid: 2
        table_contents @ 0xA20: 
            sector_id: 25
            picture_id: 2
            u32 @ 0xA28: 1
            x: 509
            y: 288
            u32 @ 0xA30: 0
    - 
        id: 159
        u32 @ 0xA38: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11865
        text_dllid: 2
        table_contents @ 0xA4C: 
            sector_id: 25
            picture_id: 3
            u32 @ 0xA54: 1
            x: 526
            y: 269
            u32 @ 0xA5C: 0
    - 
        id: 160
        u32 @ 0xA64: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11872
        text_dllid: 2
        table_contents @ 0xA78: 
            sector_id: 26
            picture_id: 9
            u32 @ 0xA80: 1
            x: 381
            y: 701
            u32 @ 0xA88: 0
    - 
        id: 161
        u32 @ 0xA90: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11873
        text_dllid: 2
        table_contents @ 0xAA4: 
            sector_id: 26
            picture_id: 4
            u32 @ 0xAAC: 1
            x: 408
            y: 673
            u32 @ 0xAB4: 0
    - 
        id: 162
        u32 @ 0xABC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11874
        text_dllid: 2
        table_contents @ 0xAD0: 
            sector_id: 26
            picture_id: 5
            u32 @ 0xAD8: 1
            x: 417
            y: 712
            u32 @ 0xAE0: 0
    - 
        id: 163
        u32 @ 0xAE8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11875
        text_dllid: 2
        table_contents @ 0xAFC: 
            sector_id: 26
            picture_id: 11
            u32 @ 0xB04: 1
            x: 371
            y: 740
            u32 @ 0xB0C: 0
    - 
        id: 164
        u32 @ 0xB14: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11876
        text_dllid: 2
        table_contents @ 0xB28: 
            sector_id: 26
            picture_id: 19
            u32 @ 0xB30: 1
            x: 393
            y: 743
            u32 @ 0xB38: 0
    - 
        id: 165
        u32 @ 0xB40: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11877
        text_dllid: 2
        table_contents @ 0xB54: 
            sector_id: 26
            picture_id: 6
            u32 @ 0xB5C: 1
            x: 418
            y: 747
            u32 @ 0xB64: 0
    - 
        id: 166
        u32 @ 0xB6C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11878
        text_dllid: 2
        table_contents @ 0xB80: 
            sector_id: 26
            picture_id: 1
            u32 @ 0xB88: 1
            x: 385
            y: 682
            u32 @ 0xB90: 0
    - 
        id: 167
        u32 @ 0xB98: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11879
        text_dllid: 2
        table_contents @ 0xBAC: 
            sector_id: 26
            picture_id: 13
            u32 @ 0xBB4: 1
            x: 396
            y: 719
            u32 @ 0xBBC: 0
    - 
        id: 168
        u32 @ 0xBC4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11880
        text_dllid: 2
        table_contents @ 0xBD8: 
            sector_id: 26
            picture_id: 19
            u32 @ 0xBE0: 1
            x: 366
            y: 719
            u32 @ 0xBE8: 0
    - 
        id: 169
        u32 @ 0xBF0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11881
        text_dllid: 2
        table_contents @ 0xC04: 
            sector_id: 26
            picture_id: 11
            u32 @ 0xC0C: 1
            x: 364
            y: 670
            u32 @ 0xC14: 0
    - 
        id: 170
        u32 @ 0xC1C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11888
        text_dllid: 2
        table_contents @ 0xC30: 
            sector_id: 27
            picture_id: 7
            u32 @ 0xC38: 1
            x: 439
            y: 532
            u32 @ 0xC40: 0
    - 
        id: 171
        u32 @ 0xC48: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11889
        text_dllid: 2
        table_contents @ 0xC5C: 
            sector_id: 27
            picture_id: 2
            u32 @ 0xC64: 1
            x: 430
            y: 555
            u32 @ 0xC6C: 0
    - 
        id: 172
        u32 @ 0xC74: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11890
        text_dllid: 2
        table_contents @ 0xC88: 
            sector_id: 27
            picture_id: 13
            u32 @ 0xC90: 1
            x: 398
            y: 605
            u32 @ 0xC98: 0
    - 
        id: 173
        u32 @ 0xCA0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11891
        text_dllid: 2
        table_contents @ 0xCB4: 
            sector_id: 27
            picture_id: 3
            u32 @ 0xCBC: 1
            x: 412
            y: 581
            u32 @ 0xCC4: 0
    - 
        id: 174
        u32 @ 0xCCC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11892
        text_dllid: 2
        table_contents @ 0xCE0: 
            sector_id: 27
            picture_id: 13
            u32 @ 0xCE8: 1
            x: 390
            y: 539
            u32 @ 0xCF0: 0
    - 
        id: 175
        u32 @ 0xCF8: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11893
        text_dllid: 2
        table_contents @ 0xD0C: 
            sector_id: 27
            picture_id: 8
            u32 @ 0xD14: 1
            x: 432
            y: 586
            u32 @ 0xD1C: 0
    - 
        id: 176
        u32 @ 0xD24: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11894
        text_dllid: 2
        table_contents @ 0xD38: 
            sector_id: 27
            picture_id: 4
            u32 @ 0xD40: 1
            x: 393
            y: 586
            u32 @ 0xD48: 0
    - 
        id: 177
        u32 @ 0xD50: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11895
        text_dllid: 2
        table_contents @ 0xD64: 
            sector_id: 27
            picture_id: 5
            u32 @ 0xD6C: 1
            x: 408
            y: 553
            u32 @ 0xD74: 0
    - 
        id: 178
        u32 @ 0xD7C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11896
        text_dllid: 2
        table_contents @ 0xD90: 
            sector_id: 27
            picture_id: 6
            u32 @ 0xD98: 1
            x: 420
            y: 534
            u32 @ 0xDA0: 0
    - 
        id: 179
        u32 @ 0xDA8: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11897
        text_dllid: 2
        table_contents @ 0xDBC: 
            sector_id: 27
            picture_id: 1
            u32 @ 0xDC4: 1
            x: 427
            y: 607
            u32 @ 0xDCC: 0
    - 
        id: 180
        u32 @ 0xDD4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11904
        text_dllid: 2
        table_contents @ 0xDE8: 
            sector_id: 28
            picture_id: 1
            u32 @ 0xDF0: 1
            x: 594
            y: 408
            u32 @ 0xDF8: 0
    - 
        id: 181
        u32 @ 0xE00: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11905
        text_dllid: 2
        table_contents @ 0xE14: 
            sector_id: 28
            picture_id: 8
            u32 @ 0xE1C: 1
            x: 602
            y: 426
            u32 @ 0xE24: 0
    - 
        id: 182
        u32 @ 0xE2C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11906
        text_dllid: 2
        table_contents @ 0xE40: 
            sector_id: 28
            picture_id: 2
            u32 @ 0xE48: 1
            x: 641
            y: 450
            u32 @ 0xE50: 0
    - 
        id: 183
        u32 @ 0xE58: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11907
        text_dllid: 2
        table_contents @ 0xE6C: 
            sector_id: 28
            picture_id: 3
            u32 @ 0xE74: 1
            x: 639
            y: 377
            u32 @ 0xE7C: 0
    - 
        id: 184
        u32 @ 0xE84: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11908
        text_dllid: 2
        table_contents @ 0xE98: 
            sector_id: 28
            picture_id: 4
            u32 @ 0xEA0: 1
            x: 614
            y: 382
            u32 @ 0xEA8: 0
    - 
        id: 185
        u32 @ 0xEB0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11909
        text_dllid: 2
        table_contents @ 0xEC4: 
            sector_id: 28
            picture_id: 5
            u32 @ 0xECC: 1
            x: 628
            y: 431
            u32 @ 0xED4: 0
    - 
        id: 186
        u32 @ 0xEDC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11910
        text_dllid: 2
        table_contents @ 0xEF0: 
            sector_id: 28
            picture_id: 11
            u32 @ 0xEF8: 1
            x: 622
            y: 412
            u32 @ 0xF00: 0
    - 
        id: 187
        u32 @ 0xF08: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11911
        text_dllid: 2
        table_contents @ 0xF1C: 
            sector_id: 28
            picture_id: 19
            u32 @ 0xF24: 1
            x: 616
            y: 450
            u32 @ 0xF2C: 0
    - 
        id: 188
        u32 @ 0xF34: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11912
        text_dllid: 2
        table_contents @ 0xF48: 
            sector_id: 28
            picture_id: 11
            u32 @ 0xF50: 1
            x: 641
            y: 401
            u32 @ 0xF58: 0
    - 
        id: 189
        u32 @ 0xF60: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 11913
        text_dllid: 2
        table_contents @ 0xF74: 
            sector_id: 28
            picture_id: 6
            u32 @ 0xF7C: 1
            x: 594
            y: 384
            u32 @ 0xF84: 0
    - 
        id: 190
        u32 @ 0xF8C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11920
        text_dllid: 2
        table_contents @ 0xFA0: 
            sector_id: 29
            picture_id: 13
            u32 @ 0xFA8: 1
            x: 643
            y: 272
            u32 @ 0xFB0: 0
    - 
        id: 191
        u32 @ 0xFB8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11921
        text_dllid: 2
        table_contents @ 0xFCC: 
            sector_id: 29
            picture_id: 1
            u32 @ 0xFD4: 1
            x: 651
            y: 295
            u32 @ 0xFDC: 0
    - 
        id: 192
        u32 @ 0xFE4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11922
        text_dllid: 2
        table_contents @ 0xFF8: 
            sector_id: 29
            picture_id: 2
            u32 @ 0x1000: 1
            x: 609
            y: 286
            u32 @ 0x1008: 0
    - 
        id: 193
        u32 @ 0x1010: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11923
        text_dllid: 2
        table_contents @ 0x1024: 
            sector_id: 29
            picture_id: 20
            u32 @ 0x102C: 1
            x: 655
            y: 323
            u32 @ 0x1034: 0
    - 
        id: 194
        u32 @ 0x103C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11924
        text_dllid: 2
        table_contents @ 0x1050: 
            sector_id: 29
            picture_id: 21
            u32 @ 0x1058: 1
            x: 626
            y: 326
            u32 @ 0x1060: 0
    - 
        id: 195
        u32 @ 0x1068: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11925
        text_dllid: 2
        table_contents @ 0x107C: 
            sector_id: 29
            picture_id: 8
            u32 @ 0x1084: 1
            x: 601
            y: 262
            u32 @ 0x108C: 0
    - 
        id: 196
        u32 @ 0x1094: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11926
        text_dllid: 2
        table_contents @ 0x10A8: 
            sector_id: 29
            picture_id: 7
            u32 @ 0x10B0: 1
            x: 602
            y: 335
            u32 @ 0x10B8: 0
    - 
        id: 197
        u32 @ 0x10C0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11927
        text_dllid: 2
        table_contents @ 0x10D4: 
            sector_id: 29
            picture_id: 13
            u32 @ 0x10DC: 1
            x: 634
            y: 307
            u32 @ 0x10E4: 0
    - 
        id: 198
        u32 @ 0x10EC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11928
        text_dllid: 2
        table_contents @ 0x1100: 
            sector_id: 29
            picture_id: 11
            u32 @ 0x1108: 1
            x: 622
            y: 267
            u32 @ 0x1110: 0
    - 
        id: 199
        u32 @ 0x1118: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 11929
        text_dllid: 2
        table_contents @ 0x112C: 
            sector_id: 29
            picture_id: 8
            u32 @ 0x1134: 1
            x: 601
            y: 309
            u32 @ 0x113C: 0
    - 
        id: 200
        u32 @ 0x1144: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12032
        text_dllid: 2
        table_contents @ 0x1158: 
            sector_id: 30
            picture_id: 11
            u32 @ 0x1160: 1
            x: 791
            y: 623
            u32 @ 0x1168: 0
    - 
        id: 201
        u32 @ 0x1170: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12033
        text_dllid: 2
        table_contents @ 0x1184: 
            sector_id: 30
            picture_id: 13
            u32 @ 0x118C: 1
            x: 768
            y: 560
            u32 @ 0x1194: 0
    - 
        id: 202
        u32 @ 0x119C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12034
        text_dllid: 2
        table_contents @ 0x11B0: 
            sector_id: 30
            picture_id: 3
            u32 @ 0x11B8: 1
            x: 742
            y: 555
            u32 @ 0x11C0: 0
    - 
        id: 203
        u32 @ 0x11C8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12035
        text_dllid: 2
        table_contents @ 0x11DC: 
            sector_id: 30
            picture_id: 13
            u32 @ 0x11E4: 1
            x: 761
            y: 579
            u32 @ 0x11EC: 0
    - 
        id: 204
        u32 @ 0x11F4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12036
        text_dllid: 2
        table_contents @ 0x1208: 
            sector_id: 30
            picture_id: 11
            u32 @ 0x1210: 1
            x: 769
            y: 630
            u32 @ 0x1218: 0
    - 
        id: 205
        u32 @ 0x1220: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12037
        text_dllid: 2
        table_contents @ 0x1234: 
            sector_id: 30
            picture_id: 15
            u32 @ 0x123C: 1
            x: 746
            y: 621
            u32 @ 0x1244: 0
    - 
        id: 206
        u32 @ 0x124C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12038
        text_dllid: 2
        table_contents @ 0x1260: 
            sector_id: 30
            picture_id: 7
            u32 @ 0x1268: 1
            x: 771
            y: 609
            u32 @ 0x1270: 0
    - 
        id: 207
        u32 @ 0x1278: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12039
        text_dllid: 2
        table_contents @ 0x128C: 
            sector_id: 30
            picture_id: 4
            u32 @ 0x1294: 1
            x: 790
            y: 558
            u32 @ 0x129C: 0
    - 
        id: 208
        u32 @ 0x12A4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12040
        text_dllid: 2
        table_contents @ 0x12B8: 
            sector_id: 30
            picture_id: 5
            u32 @ 0x12C0: 1
            x: 791
            y: 583
            u32 @ 0x12C8: 0
    - 
        id: 209
        u32 @ 0x12D0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12041
        text_dllid: 2
        table_contents @ 0x12E4: 
            sector_id: 30
            picture_id: 19
            u32 @ 0x12EC: 1
            x: 751
            y: 600
            u32 @ 0x12F4: 0
    - 
        id: 210
        u32 @ 0x12FC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12048
        text_dllid: 2
        table_contents @ 0x1310: 
            sector_id: 31
            picture_id: 10
            u32 @ 0x1318: 1
            x: 280
            y: 583
            u32 @ 0x1320: 0
    - 
        id: 211
        u32 @ 0x1328: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12049
        text_dllid: 2
        table_contents @ 0x133C: 
            sector_id: 31
            picture_id: 20
            u32 @ 0x1344: 1
            x: 226
            y: 642
            u32 @ 0x134C: 0
    - 
        id: 212
        u32 @ 0x1354: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12050
        text_dllid: 2
        table_contents @ 0x1368: 
            sector_id: 31
            picture_id: 20
            u32 @ 0x1370: 1
            x: 258
            y: 595
            u32 @ 0x1378: 0
    - 
        id: 213
        u32 @ 0x1380: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12051
        text_dllid: 2
        table_contents @ 0x1394: 
            sector_id: 31
            picture_id: 11
            u32 @ 0x139C: 1
            x: 245
            y: 633
            u32 @ 0x13A4: 0
    - 
        id: 214
        u32 @ 0x13AC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12052
        text_dllid: 2
        table_contents @ 0x13C0: 
            sector_id: 31
            picture_id: 19
            u32 @ 0x13C8: 1
            x: 240
            y: 612
            u32 @ 0x13D0: 0
    - 
        id: 215
        u32 @ 0x13D8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12053
        text_dllid: 2
        table_contents @ 0x13EC: 
            sector_id: 31
            picture_id: 6
            u32 @ 0x13F4: 1
            x: 253
            y: 654
            u32 @ 0x13FC: 0
    - 
        id: 216
        u32 @ 0x1404: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12054
        text_dllid: 2
        table_contents @ 0x1418: 
            sector_id: 31
            picture_id: 9
            u32 @ 0x1420: 1
            x: 272
            y: 644
            u32 @ 0x1428: 0
    - 
        id: 217
        u32 @ 0x1430: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12055
        text_dllid: 2
        table_contents @ 0x1444: 
            sector_id: 31
            picture_id: 1
            u32 @ 0x144C: 1
            x: 277
            y: 605
            u32 @ 0x1454: 0
    - 
        id: 218
        u32 @ 0x145C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12056
        text_dllid: 2
        table_contents @ 0x1470: 
            sector_id: 31
            picture_id: 20
            u32 @ 0x1478: 1
            x: 234
            y: 593
            u32 @ 0x1480: 0
    - 
        id: 219
        u32 @ 0x1488: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12057
        text_dllid: 2
        table_contents @ 0x149C: 
            sector_id: 31
            picture_id: 2
            u32 @ 0x14A4: 1
            x: 226
            y: 572
            u32 @ 0x14AC: 0
    - 
        id: 220
        u32 @ 0x14B4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12064
        text_dllid: 2
        table_contents @ 0x14C8: 
            sector_id: 32
            picture_id: 19
            u32 @ 0x14D0: 1
            x: 550
            y: 213
            u32 @ 0x14D8: 0
    - 
        id: 221
        u32 @ 0x14E0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12065
        text_dllid: 2
        table_contents @ 0x14F4: 
            sector_id: 32
            picture_id: 14
            u32 @ 0x14FC: 1
            x: 543
            y: 166
            u32 @ 0x1504: 0
    - 
        id: 222
        u32 @ 0x150C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12066
        text_dllid: 2
        table_contents @ 0x1520: 
            sector_id: 32
            picture_id: 22
            u32 @ 0x1528: 1
            x: 498
            y: 190
            u32 @ 0x1530: 0
    - 
        id: 223
        u32 @ 0x1538: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12067
        text_dllid: 2
        table_contents @ 0x154C: 
            sector_id: 32
            picture_id: 9
            u32 @ 0x1554: 1
            x: 513
            y: 171
            u32 @ 0x155C: 0
    - 
        id: 224
        u32 @ 0x1564: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12068
        text_dllid: 2
        table_contents @ 0x1578: 
            sector_id: 32
            picture_id: 11
            u32 @ 0x1580: 1
            x: 533
            y: 190
            u32 @ 0x1588: 0
    - 
        id: 225
        u32 @ 0x1590: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12069
        text_dllid: 2
        table_contents @ 0x15A4: 
            sector_id: 32
            picture_id: 13
            u32 @ 0x15AC: 1
            x: 518
            y: 148
            u32 @ 0x15B4: 0
    - 
        id: 226
        u32 @ 0x15BC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12070
        text_dllid: 2
        table_contents @ 0x15D0: 
            sector_id: 32
            picture_id: 3
            u32 @ 0x15D8: 1
            x: 496
            y: 136
            u32 @ 0x15E0: 0
    - 
        id: 227
        u32 @ 0x15E8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12071
        text_dllid: 2
        table_contents @ 0x15FC: 
            sector_id: 32
            picture_id: 11
            u32 @ 0x1604: 1
            x: 540
            y: 138
            u32 @ 0x160C: 0
    - 
        id: 228
        u32 @ 0x1614: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12072
        text_dllid: 2
        table_contents @ 0x1628: 
            sector_id: 32
            picture_id: 8
            u32 @ 0x1630: 1
            x: 494
            y: 164
            u32 @ 0x1638: 0
    - 
        id: 229
        u32 @ 0x1640: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12073
        text_dllid: 2
        table_contents @ 0x1654: 
            sector_id: 32
            picture_id: 18
            u32 @ 0x165C: 1
            x: 515
            y: 209
            u32 @ 0x1664: 0
    - 
        id: 230
        u32 @ 0x166C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12080
        text_dllid: 2
        table_contents @ 0x1680: 
            sector_id: 33
            picture_id: 4
            u32 @ 0x1688: 1
            x: 216
            y: 162
            u32 @ 0x1690: 0
    - 
        id: 231
        u32 @ 0x1698: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12081
        text_dllid: 2
        table_contents @ 0x16AC: 
            sector_id: 33
            picture_id: 20
            u32 @ 0x16B4: 1
            x: 238
            y: 157
            u32 @ 0x16BC: 0
    - 
        id: 232
        u32 @ 0x16C4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12082
        text_dllid: 2
        table_contents @ 0x16D8: 
            sector_id: 33
            picture_id: 15
            u32 @ 0x16E0: 1
            x: 196
            y: 199
            u32 @ 0x16E8: 0
    - 
        id: 233
        u32 @ 0x16F0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12083
        text_dllid: 2
        table_contents @ 0x1704: 
            sector_id: 33
            picture_id: 8
            u32 @ 0x170C: 1
            x: 199
            y: 176
            u32 @ 0x1714: 0
    - 
        id: 234
        u32 @ 0x171C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12084
        text_dllid: 2
        table_contents @ 0x1730: 
            sector_id: 33
            picture_id: 13
            u32 @ 0x1738: 1
            x: 238
            y: 194
            u32 @ 0x1740: 0
    - 
        id: 235
        u32 @ 0x1748: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12085
        text_dllid: 2
        table_contents @ 0x175C: 
            sector_id: 33
            picture_id: 8
            u32 @ 0x1764: 1
            x: 206
            y: 230
            u32 @ 0x176C: 0
    - 
        id: 236
        u32 @ 0x1774: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12086
        text_dllid: 2
        table_contents @ 0x1788: 
            sector_id: 33
            picture_id: 8
            u32 @ 0x1790: 1
            x: 234
            y: 223
            u32 @ 0x1798: 0
    - 
        id: 237
        u32 @ 0x17A0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12087
        text_dllid: 2
        table_contents @ 0x17B4: 
            sector_id: 33
            picture_id: 19
            u32 @ 0x17BC: 1
            x: 219
            y: 192
            u32 @ 0x17C4: 0
    - 
        id: 238
        u32 @ 0x17CC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12088
        text_dllid: 2
        table_contents @ 0x17E0: 
            sector_id: 33
            picture_id: 13
            u32 @ 0x17E8: 1
            x: 214
            y: 211
            u32 @ 0x17F0: 0
    - 
        id: 239
        u32 @ 0x17F8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12089
        text_dllid: 2
        table_contents @ 0x180C: 
            sector_id: 33
            picture_id: 8
            u32 @ 0x1814: 1
            x: 248
            y: 176
            u32 @ 0x181C: 0
    - 
        id: 240
        u32 @ 0x1824: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12096
        text_dllid: 2
        table_contents @ 0x1838: 
            sector_id: 34
            picture_id: 5
            u32 @ 0x1840: 1
            x: 722
            y: 755
            u32 @ 0x1848: 0
    - 
        id: 241
        u32 @ 0x1850: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12097
        text_dllid: 2
        table_contents @ 0x1864: 
            sector_id: 34
            picture_id: 19
            u32 @ 0x186C: 1
            x: 712
            y: 736
            u32 @ 0x1874: 0
    - 
        id: 242
        u32 @ 0x187C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12098
        text_dllid: 2
        table_contents @ 0x1890: 
            sector_id: 34
            picture_id: 13
            u32 @ 0x1898: 1
            x: 754
            y: 726
            u32 @ 0x18A0: 0
    - 
        id: 243
        u32 @ 0x18A8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12099
        text_dllid: 2
        table_contents @ 0x18BC: 
            sector_id: 34
            picture_id: 6
            u32 @ 0x18C4: 1
            x: 742
            y: 689
            u32 @ 0x18CC: 0
    - 
        id: 244
        u32 @ 0x18D4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12100
        text_dllid: 2
        table_contents @ 0x18E8: 
            sector_id: 34
            picture_id: 1
            u32 @ 0x18F0: 1
            x: 709
            y: 696
            u32 @ 0x18F8: 0
    - 
        id: 245
        u32 @ 0x1900: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12101
        text_dllid: 2
        table_contents @ 0x1914: 
            sector_id: 34
            picture_id: 13
            u32 @ 0x191C: 1
            x: 702
            y: 762
            u32 @ 0x1924: 0
    - 
        id: 246
        u32 @ 0x192C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12102
        text_dllid: 2
        table_contents @ 0x1940: 
            sector_id: 34
            picture_id: 20
            u32 @ 0x1948: 1
            x: 727
            y: 715
            u32 @ 0x1950: 0
    - 
        id: 247
        u32 @ 0x1958: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12103
        text_dllid: 2
        table_contents @ 0x196C: 
            sector_id: 34
            picture_id: 8
            u32 @ 0x1974: 1
            x: 741
            y: 769
            u32 @ 0x197C: 0
    - 
        id: 248
        u32 @ 0x1984: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12104
        text_dllid: 2
        table_contents @ 0x1998: 
            sector_id: 34
            picture_id: 19
            u32 @ 0x19A0: 1
            x: 747
            y: 747
            u32 @ 0x19A8: 0
    - 
        id: 249
        u32 @ 0x19B0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12105
        text_dllid: 2
        table_contents @ 0x19C4: 
            sector_id: 34
            picture_id: 9
            u32 @ 0x19CC: 1
            x: 700
            y: 717
            u32 @ 0x19D4: 0
    - 
        id: 250
        u32 @ 0x19DC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12112
        text_dllid: 2
        table_contents @ 0x19F0: 
            sector_id: 35
            picture_id: 11
            u32 @ 0x19F8: 1
            x: 165
            y: 305
            u32 @ 0x1A00: 0
    - 
        id: 251
        u32 @ 0x1A08: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12113
        text_dllid: 2
        table_contents @ 0x1A1C: 
            sector_id: 35
            picture_id: 13
            u32 @ 0x1A24: 1
            x: 162
            y: 333
            u32 @ 0x1A2C: 0
    - 
        id: 252
        u32 @ 0x1A34: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12114
        text_dllid: 2
        table_contents @ 0x1A48: 
            sector_id: 35
            picture_id: 2
            u32 @ 0x1A50: 1
            x: 127
            y: 359
            u32 @ 0x1A58: 0
    - 
        id: 253
        u32 @ 0x1A60: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12115
        text_dllid: 2
        table_contents @ 0x1A74: 
            sector_id: 35
            picture_id: 3
            u32 @ 0x1A7C: 1
            x: 140
            y: 288
            u32 @ 0x1A84: 0
    - 
        id: 254
        u32 @ 0x1A8C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12116
        text_dllid: 2
        table_contents @ 0x1AA0: 
            sector_id: 35
            picture_id: 13
            u32 @ 0x1AA8: 1
            x: 118
            y: 340
            u32 @ 0x1AB0: 0
    - 
        id: 255
        u32 @ 0x1AB8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12117
        text_dllid: 2
        table_contents @ 0x1ACC: 
            sector_id: 35
            picture_id: 18
            u32 @ 0x1AD4: 1
            x: 121
            y: 302
            u32 @ 0x1ADC: 0
    - 
        id: 256
        u32 @ 0x1AE4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12118
        text_dllid: 2
        table_contents @ 0x1AF8: 
            sector_id: 35
            picture_id: 4
            u32 @ 0x1B00: 1
            x: 175
            y: 359
            u32 @ 0x1B08: 0
    - 
        id: 257
        u32 @ 0x1B10: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12119
        text_dllid: 2
        table_contents @ 0x1B24: 
            sector_id: 35
            picture_id: 5
            u32 @ 0x1B2C: 1
            x: 142
            y: 340
            u32 @ 0x1B34: 0
    - 
        id: 258
        u32 @ 0x1B3C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12120
        text_dllid: 2
        table_contents @ 0x1B50: 
            sector_id: 35
            picture_id: 7
            u32 @ 0x1B58: 1
            x: 133
            y: 321
            u32 @ 0x1B60: 0
    - 
        id: 259
        u32 @ 0x1B68: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12121
        text_dllid: 2
        table_contents @ 0x1B7C: 
            sector_id: 35
            picture_id: 11
            u32 @ 0x1B84: 1
            x: 147
            y: 361
            u32 @ 0x1B8C: 0
    - 
        id: 260
        u32 @ 0x1B94: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12128
        text_dllid: 2
        table_contents @ 0x1BA8: 
            sector_id: 36
            picture_id: 19
            u32 @ 0x1BB0: 1
            x: 326
            y: 284
            u32 @ 0x1BB8: 0
    - 
        id: 261
        u32 @ 0x1BC0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12129
        text_dllid: 2
        table_contents @ 0x1BD4: 
            sector_id: 36
            picture_id: 11
            u32 @ 0x1BDC: 1
            x: 339
            y: 316
            u32 @ 0x1BE4: 0
    - 
        id: 262
        u32 @ 0x1BEC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12130
        text_dllid: 2
        table_contents @ 0x1C00: 
            sector_id: 36
            picture_id: 6
            u32 @ 0x1C08: 1
            x: 358
            y: 333
            u32 @ 0x1C10: 0
    - 
        id: 263
        u32 @ 0x1C18: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12131
        text_dllid: 2
        table_contents @ 0x1C2C: 
            sector_id: 36
            picture_id: 13
            u32 @ 0x1C34: 1
            x: 322
            y: 260
            u32 @ 0x1C3C: 0
    - 
        id: 264
        u32 @ 0x1C44: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12132
        text_dllid: 2
        table_contents @ 0x1C58: 
            sector_id: 36
            picture_id: 1
            u32 @ 0x1C60: 1
            x: 378
            y: 305
            u32 @ 0x1C68: 0
    - 
        id: 265
        u32 @ 0x1C70: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12133
        text_dllid: 2
        table_contents @ 0x1C84: 
            sector_id: 36
            picture_id: 23
            u32 @ 0x1C8C: 1
            x: 346
            y: 295
            u32 @ 0x1C94: 0
    - 
        id: 266
        u32 @ 0x1C9C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12134
        text_dllid: 2
        table_contents @ 0x1CB0: 
            sector_id: 36
            picture_id: 2
            u32 @ 0x1CB8: 1
            x: 373
            y: 272
            u32 @ 0x1CC0: 0
    - 
        id: 267
        u32 @ 0x1CC8: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12135
        text_dllid: 2
        table_contents @ 0x1CDC: 
            sector_id: 36
            picture_id: 3
            u32 @ 0x1CE4: 1
            x: 322
            y: 333
            u32 @ 0x1CEC: 0
    - 
        id: 268
        u32 @ 0x1CF4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12136
        text_dllid: 2
        table_contents @ 0x1D08: 
            sector_id: 36
            picture_id: 13
            u32 @ 0x1D10: 1
            x: 359
            y: 314
            u32 @ 0x1D18: 0
    - 
        id: 269
        u32 @ 0x1D20: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12137
        text_dllid: 2
        table_contents @ 0x1D34: 
            sector_id: 36
            picture_id: 4
            u32 @ 0x1D3C: 1
            x: 348
            y: 255
            u32 @ 0x1D44: 0
    - 
        id: 270
        u32 @ 0x1D4C: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12144
        text_dllid: 2
        table_contents @ 0x1D60: 
            sector_id: 37
            picture_id: 5
            u32 @ 0x1D68: 1
            x: 560
            y: 548
            u32 @ 0x1D70: 0
    - 
        id: 271
        u32 @ 0x1D78: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12145
        text_dllid: 2
        table_contents @ 0x1D8C: 
            sector_id: 37
            picture_id: 24
            u32 @ 0x1D94: 1
            x: 535
            y: 590
            u32 @ 0x1D9C: 0
    - 
        id: 272
        u32 @ 0x1DA4: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12146
        text_dllid: 2
        table_contents @ 0x1DB8: 
            sector_id: 37
            picture_id: 7
            u32 @ 0x1DC0: 1
            x: 555
            y: 590
            u32 @ 0x1DC8: 0
    - 
        id: 273
        u32 @ 0x1DD0: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12147
        text_dllid: 2
        table_contents @ 0x1DE4: 
            sector_id: 37
            picture_id: 6
            u32 @ 0x1DEC: 1
            x: 574
            y: 609
            u32 @ 0x1DF4: 0
    - 
        id: 274
        u32 @ 0x1DFC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12148
        text_dllid: 2
        table_contents @ 0x1E10: 
            sector_id: 37
            picture_id: 1
            u32 @ 0x1E18: 1
            x: 565
            y: 569
            u32 @ 0x1E20: 0
    - 
        id: 275
        u32 @ 0x1E28: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12149
        text_dllid: 2
        table_contents @ 0x1E3C: 
            sector_id: 37
            picture_id: 8
            u32 @ 0x1E44: 1
            x: 540
            y: 560
            u32 @ 0x1E4C: 0
    - 
        id: 276
        u32 @ 0x1E54: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12150
        text_dllid: 2
        table_contents @ 0x1E68: 
            sector_id: 37
            picture_id: 13
            u32 @ 0x1E70: 1
            x: 547
            y: 616
            u32 @ 0x1E78: 0
    - 
        id: 277
        u32 @ 0x1E80: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12151
        text_dllid: 2
        table_contents @ 0x1E94: 
            sector_id: 37
            picture_id: 2
            u32 @ 0x1E9C: 1
            x: 584
            y: 544
            u32 @ 0x1EA4: 0
    - 
        id: 278
        u32 @ 0x1EAC: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12152
        text_dllid: 2
        table_contents @ 0x1EC0: 
            sector_id: 37
            picture_id: 14
            u32 @ 0x1EC8: 1
            x: 531
            y: 539
            u32 @ 0x1ED0: 0
    - 
        id: 279
        u32 @ 0x1ED8: 1
        production: 0
        next_production: 0
        type: 144
        text_resid: 12153
        text_dllid: 2
        table_contents @ 0x1EEC: 
            sector_id: 37
            picture_id: 25
            u32 @ 0x1EF4: 1
            x: 584
            y: 579
            u32 @ 0x1EFC: 0
    - 
        id: 280
        u32 @ 0x1F04: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12160
        text_dllid: 2
        table_contents @ 0x1F18: 
            sector_id: 38
            picture_id: 19
            u32 @ 0x1F20: 1
            x: 727
            y: 523
            u32 @ 0x1F28: 0
    - 
        id: 281
        u32 @ 0x1F30: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12161
        text_dllid: 2
        table_contents @ 0x1F44: 
            sector_id: 38
            picture_id: 3
            u32 @ 0x1F4C: 1
            x: 744
            y: 511
            u32 @ 0x1F54: 0
    - 
        id: 282
        u32 @ 0x1F5C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12162
        text_dllid: 2
        table_contents @ 0x1F70: 
            sector_id: 38
            picture_id: 26
            u32 @ 0x1F78: 1
            x: 724
            y: 490
            u32 @ 0x1F80: 0
    - 
        id: 283
        u32 @ 0x1F88: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12163
        text_dllid: 2
        table_contents @ 0x1F9C: 
            sector_id: 38
            picture_id: 13
            u32 @ 0x1FA4: 1
            x: 739
            y: 469
            u32 @ 0x1FAC: 0
    - 
        id: 284
        u32 @ 0x1FB4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12164
        text_dllid: 2
        table_contents @ 0x1FC8: 
            sector_id: 38
            picture_id: 20
            u32 @ 0x1FD0: 1
            x: 744
            y: 448
            u32 @ 0x1FD8: 0
    - 
        id: 285
        u32 @ 0x1FE0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12165
        text_dllid: 2
        table_contents @ 0x1FF4: 
            sector_id: 38
            picture_id: 4
            u32 @ 0x1FFC: 1
            x: 774
            y: 457
            u32 @ 0x2004: 0
    - 
        id: 286
        u32 @ 0x200C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12166
        text_dllid: 2
        table_contents @ 0x2020: 
            sector_id: 38
            picture_id: 11
            u32 @ 0x2028: 1
            x: 773
            y: 490
            u32 @ 0x2030: 0
    - 
        id: 287
        u32 @ 0x2038: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12167
        text_dllid: 2
        table_contents @ 0x204C: 
            sector_id: 38
            picture_id: 19
            u32 @ 0x2054: 1
            x: 724
            y: 445
            u32 @ 0x205C: 0
    - 
        id: 288
        u32 @ 0x2064: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12168
        text_dllid: 2
        table_contents @ 0x2078: 
            sector_id: 38
            picture_id: 5
            u32 @ 0x2080: 1
            x: 764
            y: 513
            u32 @ 0x2088: 0
    - 
        id: 289
        u32 @ 0x2090: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12169
        text_dllid: 2
        table_contents @ 0x20A4: 
            sector_id: 38
            picture_id: 20
            u32 @ 0x20AC: 1
            x: 747
            y: 490
            u32 @ 0x20B4: 0
    - 
        id: 290
        u32 @ 0x20BC: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12176
        text_dllid: 2
        table_contents @ 0x20D0: 
            sector_id: 39
            picture_id: 9
            u32 @ 0x20D8: 1
            x: 601
            y: 776
            u32 @ 0x20E0: 0
    - 
        id: 291
        u32 @ 0x20E8: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12177
        text_dllid: 2
        table_contents @ 0x20FC: 
            sector_id: 39
            picture_id: 20
            u32 @ 0x2104: 1
            x: 619
            y: 785
            u32 @ 0x210C: 0
    - 
        id: 292
        u32 @ 0x2114: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12178
        text_dllid: 2
        table_contents @ 0x2128: 
            sector_id: 39
            picture_id: 9
            u32 @ 0x2130: 1
            x: 601
            y: 832
            u32 @ 0x2138: 0
    - 
        id: 293
        u32 @ 0x2140: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12179
        text_dllid: 2
        table_contents @ 0x2154: 
            sector_id: 39
            picture_id: 9
            u32 @ 0x215C: 1
            x: 626
            y: 827
            u32 @ 0x2164: 0
    - 
        id: 294
        u32 @ 0x216C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12180
        text_dllid: 2
        table_contents @ 0x2180: 
            sector_id: 39
            picture_id: 19
            u32 @ 0x2188: 1
            x: 585
            y: 790
            u32 @ 0x2190: 0
    - 
        id: 295
        u32 @ 0x2198: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12181
        text_dllid: 2
        table_contents @ 0x21AC: 
            sector_id: 39
            picture_id: 6
            u32 @ 0x21B4: 1
            x: 634
            y: 762
            u32 @ 0x21BC: 0
    - 
        id: 296
        u32 @ 0x21C4: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12182
        text_dllid: 2
        table_contents @ 0x21D8: 
            sector_id: 39
            picture_id: 8
            u32 @ 0x21E0: 1
            x: 609
            y: 813
            u32 @ 0x21E8: 0
    - 
        id: 297
        u32 @ 0x21F0: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12183
        text_dllid: 2
        table_contents @ 0x2204: 
            sector_id: 39
            picture_id: 1
            u32 @ 0x220C: 1
            x: 584
            y: 757
            u32 @ 0x2214: 0
    - 
        id: 298
        u32 @ 0x221C: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12184
        text_dllid: 2
        table_contents @ 0x2230: 
            sector_id: 39
            picture_id: 19
            u32 @ 0x2238: 1
            x: 582
            y: 839
            u32 @ 0x2240: 0
    - 
        id: 299
        u32 @ 0x2248: 1
        production: 0
        next_production: 0
        type: 146
        text_resid: 12185
        text_dllid: 2
        table_contents @ 0x225C: 
            sector_id: 39
            picture_id: 8
            u32 @ 0x2264: 1
            x: 631
            y: 804
            u32 @ 0x226C: 0
```

the picture_id's are hardcoded to the resources in the sub_45ead0() to ENCYBMAP.DLL and sub_45bde0() to STRATEGY.DLL. sector_id maps to the sectorsd.dat.

to draw each planet in a sector use the following formula:

    x = (system.x - sector.x) * 3.009
    y = (system.y - sector.y) * 3.490

