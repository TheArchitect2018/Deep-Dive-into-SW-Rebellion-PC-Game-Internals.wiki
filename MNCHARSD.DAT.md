Minor Characters Start Data

### ImHex Format
```c++
#include <std/io.pat>

using table_entry;

fn get_text_name(u32 resid) {
   match (resid) {
    (10816): return "Ackbar";
    (10817): return "Wedge Antilles";
    (10818): return "Lando Calrissian";
    (10819): return "Chewbacca";
    (10820): return "Jan Dodonna";
    (10821): return "Crix Madine";
    (10822): return "Carlist Rieekan";
    (10823): return "Afyon";
    (10824): return "Drayson";
    (10825): return "Borsk Fey'lya";
    (10826): return "Tura Raftican";
    (10827): return "Bren Derlin";
    (10828): return "Garm Bel Iblis";
    (10829): return "Talon Karrde";
    (10830): return "Narra";
    (10831): return "Huoba Neva";
    (10832): return "Page";
    (10833): return "Syub Snunb";
    (10834): return "Adar Tallon";
    (10835): return "Sarin Virgilio";
    (10836): return "Vanden Willard";
    (10837): return "Roget Jiriss";
    (10838): return "Kaiya Andrimetrum";
    (10839): return "Mazer Rackus";
    (10840): return "Orrimaarko";
    (10841): return "Ma'w'shiye";
    (10880): return "Jerjerrod";
    (10881): return "Ozzel";
    (10882): return "Piett";
    (10883): return "Veers";
    (10884): return "Brandei";
    (10885): return "Covell";
    (10886): return "Dorja";
    (10887): return "Bin Essada";
    (10888): return "Niles Ferrier";
    (10889): return "Grammel";
    (10890): return "Griff";
    (10891): return "Klev";
    (10892): return "Needa";
    (10893): return "Bane Nothos";
    (10894): return "Orlok";
    (10895): return "Pellaeon";
    (10896): return "Screed";
    (10897): return "Thrawn";
    (10898): return "Zuggs";
    (10899): return "Daala";
    (10900): return "Pter Thanas";
    (10901): return "Bevel Lemelisk";
    (10902): return "Shenir Rix";
    (10903): return "Noval Garaint";
    (10904): return "Garindan";
    (10905): return "Menndo";
    (10906): return "Labansat";
    (10907): return "Villar";   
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
    u32 alliance;
    u32 empire;
    u32 refined_material_cost;
    u32 maintenance_cost;
    u32 research_order;
    u32 research_difficulty;
    u32 diplomacy_base;
    u32 diplomacy_variance;
    u32 espionage_base;
    u32 espionage_variance;
    u32 ship_design_base;
    u32 ship_design_variance;
    u32 troop_design_base;
    u32 troop_design_variance;
    u32 facility_design_base;
    u32 facility_desigh_variance;
    u32 combat_base;
    u32 combat_variance;
    u32 leadership_base;
    u32 leadeership_varianace;
    u32 loyalty_base;
    u32 loyalty_variance;
    u32 jedi_probability;
    u32 jedi;
    u32 jedi_level_base;
    u32 jedi_level_variance;
    u32 admiral;
    u32 commander;
    u32 general;
    u32 loyal;
    u32 jedi_teacher;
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
| `0x38000340` | 832  | 56   | Ackbar 
| `0x38000341` | 833  | 56   | Wedge Antilles 
| `0x38000342` | 834  | 56   | Lando Calrissian 
| `0x38000343` | 835  | 56   | Chewbacca
| `0x38000344` | 836  | 56   | Jan Dodonna
| `0x38000345` | 837  | 56   | Crix Madine 
| `0x38000346` | 838  | 56   | Carlist Rieekan 
| `0x38000347` | 839  | 56   | Afyon 
| `0x38000348` | 840  | 56   | Drayson 
| `0x38000349` | 841  | 56   | Borsk Fey'lya 
| `0x3800034a` | 842  | 56   | Tura Raftican 
| `0x3800034b` | 843  | 56   | Bren Derlin 
| `0x3800034c` | 844  | 56   | Garm Bel Iblis 
| `0x3800034d` | 845  | 56   | Talon Karrde 
| `0x3800034e` | 846  | 56   | Narra 
| `0x3800034f` | 847  | 56   | Huoba Neva 
| `0x38000350` | 848  | 56   | Page 
| `0x38000351` | 849  | 56   | Syub Snunb 
| `0x38000352` | 850  | 56   | Adar Tallon 
| `0x38000353` | 851  | 56   | Sarin Virgilio 
| `0x38000354` | 852  | 56   | Vanden Willard 
| `0x38000355` | 853  | 56   | Roget Jiriss 
| `0x38000356` | 854  | 56   | Kaiya Andrimetrum 
| `0x38000357` | 855  | 56   | Mazer Rackus 
| `0x38000358` | 856  | 56   | Orrimaarko 
| `0x38000359` | 857  | 56   | Ma'w'shiye 
| `0x38000380` | 896  | 56   | Jerjerrod 
| `0x38000381` | 897  | 56   | Ozzel 
| `0x38000382` | 898  | 56   | Piett 
| `0x38000383` | 899  | 56   | Veers 
| `0x38000384` | 900  | 56   | Brandei 
| `0x38000385` | 901  | 56   | Covell 
| `0x38000386` | 902  | 56   | Dorja 
| `0x38000387` | 903  | 56   | Bin Essada 
| `0x38000388` | 904  | 56   | Niles Ferrier 
| `0x38000389` | 905  | 56   | Grammel 
| `0x3800038a` | 906  | 56   | Griff 
| `0x3800038b` | 907  | 56   | Klev 
| `0x3800038c` | 908  | 56   | Needa 
| `0x3800038d` | 909  | 56   | Bane Nothos 
| `0x3800038e` | 910  | 56   | Orlok 
| `0x3800038f` | 911  | 56   | Pellaeon 
| `0x38000390` | 912  | 56   | Screed 
| `0x38000391` | 913  | 56   | Thrawn 
| `0x38000392` | 914  | 56   | Zuggs 
| `0x38000393` | 915  | 56   | Daala 
| `0x38000394` | 916  | 56   | Pter Thanas 
| `0x38000395` | 917  | 56   | Bevel Lemelisk 
| `0x38000396` | 918  | 56   | Shenir Rix 
| `0x38000397` | 919  | 56   | Noval Garaint 
| `0x38000398` | 920  | 56   | Garindan 
| `0x38000399` | 921  | 56   | Menndo 
| `0x3800039a` | 922  | 56   | Labansat 
| `0x3800039b` | 923  | 56   | Villar 

### Contents
```yaml
---
header: 
    magic: 1
    entries: 54
    current_type: 56
    sibling_type: 60
list: 
    - 
        id: 832
        u32 @ 0x14: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10816
        text_dllid: 2
        table_contents @ 0x28: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 40
            ship_design_variance: 60
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 1
            jedi_teacher: 0
    - 
        id: 833
        u32 @ 0xA8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10817
        text_dllid: 2
        table_contents @ 0xBC: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 40
            ship_design_variance: 60
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 1
            jedi_teacher: 0
    - 
        id: 834
        u32 @ 0x13C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10818
        text_dllid: 2
        table_contents @ 0x150: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 40
            facility_desigh_variance: 60
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 835
        u32 @ 0x1D0: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10819
        text_dllid: 2
        table_contents @ 0x1E4: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 90
            combat_variance: 10
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 1
            jedi_teacher: 0
    - 
        id: 836
        u32 @ 0x264: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10820
        text_dllid: 2
        table_contents @ 0x278: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 837
        u32 @ 0x2F8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10821
        text_dllid: 2
        table_contents @ 0x30C: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 40
            troop_design_variance: 60
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 838
        u32 @ 0x38C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10822
        text_dllid: 2
        table_contents @ 0x3A0: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 40
            troop_design_variance: 60
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 839
        u32 @ 0x420: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10823
        text_dllid: 2
        table_contents @ 0x434: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 20
            jedi_level_variance: 30
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 840
        u32 @ 0x4B4: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10824
        text_dllid: 2
        table_contents @ 0x4C8: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 841
        u32 @ 0x548: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10825
        text_dllid: 2
        table_contents @ 0x55C: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 80
            diplomacy_variance: 20
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 842
        u32 @ 0x5DC: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10826
        text_dllid: 2
        table_contents @ 0x5F0: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 20
            jedi_level_variance: 30
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 843
        u32 @ 0x670: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10827
        text_dllid: 2
        table_contents @ 0x684: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 844
        u32 @ 0x704: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10828
        text_dllid: 2
        table_contents @ 0x718: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 845
        u32 @ 0x798: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10829
        text_dllid: 2
        table_contents @ 0x7AC: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 80
            diplomacy_variance: 20
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 40
            facility_desigh_variance: 60
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 846
        u32 @ 0x82C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10830
        text_dllid: 2
        table_contents @ 0x840: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 847
        u32 @ 0x8C0: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10831
        text_dllid: 2
        table_contents @ 0x8D4: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 848
        u32 @ 0x954: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10832
        text_dllid: 2
        table_contents @ 0x968: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 90
            combat_variance: 10
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 849
        u32 @ 0x9E8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10833
        text_dllid: 2
        table_contents @ 0x9FC: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 30
            jedi_level_variance: 20
            admiral: 1
            commander: 1
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 850
        u32 @ 0xA7C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10834
        text_dllid: 2
        table_contents @ 0xA90: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 40
            ship_design_variance: 60
            troop_design_base: 40
            troop_design_variance: 60
            facility_design_base: 40
            facility_desigh_variance: 60
            combat_base: 0
            combat_variance: 50
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 851
        u32 @ 0xB10: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10835
        text_dllid: 2
        table_contents @ 0xB24: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 852
        u32 @ 0xBA4: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10836
        text_dllid: 2
        table_contents @ 0xBB8: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 853
        u32 @ 0xC38: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10837
        text_dllid: 2
        table_contents @ 0xC4C: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 854
        u32 @ 0xCCC: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10838
        text_dllid: 2
        table_contents @ 0xCE0: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 30
            jedi_level_variance: 20
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 855
        u32 @ 0xD60: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10839
        text_dllid: 2
        table_contents @ 0xD74: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 856
        u32 @ 0xDF4: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10840
        text_dllid: 2
        table_contents @ 0xE08: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 857
        u32 @ 0xE88: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10841
        text_dllid: 2
        table_contents @ 0xE9C: 
            alliance: 1
            empire: 0
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 896
        u32 @ 0xF1C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10880
        text_dllid: 2
        table_contents @ 0xF30: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 897
        u32 @ 0xFB0: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10881
        text_dllid: 2
        table_contents @ 0xFC4: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 898
        u32 @ 0x1044: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10882
        text_dllid: 2
        table_contents @ 0x1058: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 899
        u32 @ 0x10D8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10883
        text_dllid: 2
        table_contents @ 0x10EC: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 40
            troop_design_variance: 60
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 900
        u32 @ 0x116C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10884
        text_dllid: 2
        table_contents @ 0x1180: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 901
        u32 @ 0x1200: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10885
        text_dllid: 2
        table_contents @ 0x1214: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 40
            troop_design_variance: 60
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 902
        u32 @ 0x1294: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10886
        text_dllid: 2
        table_contents @ 0x12A8: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 903
        u32 @ 0x1328: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10887
        text_dllid: 2
        table_contents @ 0x133C: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 904
        u32 @ 0x13BC: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10888
        text_dllid: 2
        table_contents @ 0x13D0: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 20
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 905
        u32 @ 0x1450: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10889
        text_dllid: 2
        table_contents @ 0x1464: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 906
        u32 @ 0x14E4: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10890
        text_dllid: 2
        table_contents @ 0x14F8: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 907
        u32 @ 0x1578: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10891
        text_dllid: 2
        table_contents @ 0x158C: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 40
            ship_design_variance: 60
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 908
        u32 @ 0x160C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10892
        text_dllid: 2
        table_contents @ 0x1620: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 909
        u32 @ 0x16A0: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10893
        text_dllid: 2
        table_contents @ 0x16B4: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 910
        u32 @ 0x1734: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10894
        text_dllid: 2
        table_contents @ 0x1748: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 40
            facility_desigh_variance: 60
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 911
        u32 @ 0x17C8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10895
        text_dllid: 2
        table_contents @ 0x17DC: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 912
        u32 @ 0x185C: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10896
        text_dllid: 2
        table_contents @ 0x1870: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 913
        u32 @ 0x18F0: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10897
        text_dllid: 2
        table_contents @ 0x1904: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 40
            ship_design_variance: 60
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 100
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 0
            jedi: 0
            jedi_level_base: 0
            jedi_level_variance: 0
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 914
        u32 @ 0x1984: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10898
        text_dllid: 2
        table_contents @ 0x1998: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 915
        u32 @ 0x1A18: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10899
        text_dllid: 2
        table_contents @ 0x1A2C: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 70
            espionage_variance: 30
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 70
            combat_variance: 30
            leadership_base: 90
            leadeership_varianace: 10
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 916
        u32 @ 0x1AAC: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10900
        text_dllid: 2
        table_contents @ 0x1AC0: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 70
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 0
            combat_variance: 50
            leadership_base: 80
            leadeership_varianace: 20
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 1
            commander: 1
            general: 1
            loyal: 0
            jedi_teacher: 0
    - 
        id: 917
        u32 @ 0x1B40: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10901
        text_dllid: 2
        table_contents @ 0x1B54: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 0
            espionage_variance: 50
            ship_design_base: 50
            ship_design_variance: 50
            troop_design_base: 50
            troop_design_variance: 50
            facility_design_base: 50
            facility_desigh_variance: 50
            combat_base: 0
            combat_variance: 50
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 918
        u32 @ 0x1BD4: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10902
        text_dllid: 2
        table_contents @ 0x1BE8: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 919
        u32 @ 0x1C68: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10903
        text_dllid: 2
        table_contents @ 0x1C7C: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 90
            espionage_variance: 10
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 30
            jedi_level_variance: 20
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 920
        u32 @ 0x1CFC: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10904
        text_dllid: 2
        table_contents @ 0x1D10: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 80
            combat_variance: 20
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 921
        u32 @ 0x1D90: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10905
        text_dllid: 2
        table_contents @ 0x1DA4: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 90
            combat_variance: 10
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 922
        u32 @ 0x1E24: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10906
        text_dllid: 2
        table_contents @ 0x1E38: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 0
            facility_desigh_variance: 0
            combat_base: 90
            combat_variance: 10
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
    - 
        id: 923
        u32 @ 0x1EB8: 1
        production: 0
        next_production: 0
        type: 56
        text_resid: 10907
        text_dllid: 2
        table_contents @ 0x1ECC: 
            alliance: 0
            empire: 1
            refined_material_cost: 0
            maintenance_cost: 0
            research_order: 0
            research_difficulty: 0
            diplomacy_base: 0
            diplomacy_variance: 30
            espionage_base: 80
            espionage_variance: 20
            ship_design_base: 0
            ship_design_variance: 0
            troop_design_base: 0
            troop_design_variance: 0
            facility_design_base: 40
            facility_desigh_variance: 60
            combat_base: 70
            combat_variance: 30
            leadership_base: 0
            leadeership_varianace: 30
            loyalty_base: 100
            loyalty_variance: 0
            jedi_probability: 10
            jedi: 0
            jedi_level_base: 10
            jedi_level_variance: 40
            admiral: 0
            commander: 0
            general: 0
            loyal: 0
            jedi_teacher: 0
```