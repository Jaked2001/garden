---
{"dg-publish":true,"permalink":"/universita/magistrale/master-thesis/code-snippets-r-mt/","tags":["MT/Support"],"dg-note-properties":{"aliases":null,"Tipo":"Documentation","Stato":null,"Parents":["[[Università/Magistrale/Master Thesis/Master Thesis]]"],"Children":null,"Siblings":null,"Cover":null,"Progetto":"[[Università/Magistrale/Master Thesis/Master Thesis]]","tags":["MT/Support"]}}
---

# [[Università/Magistrale/Master Thesis/Code snippets (R) - MT\|Code snippets (R) - MT]]


In this note, I want to include several graph templates that I use for my thesis analysis in R.

```table-of-contents
```

## Naming rules


## Useful snippets

### Rename variables (traffic count)

```r title:"Title and labels"


```

### Rename variables (conflicts)

```r
backup_dfl <- df

df <- df |>
  mutate(
    Max_ConflictingSpeed_kmh = Max_ConflictingSpeed_mps * 3.6,
    Max_Speed_Obj1_mps = Max_Speed_Obj1_mps * 3.6,
    Max_Speed_Obj2_mps = Max_Speed_Obj2_mps * 3.6
  ) |>
  select(-Elapsed_hhmmss) |>
  rename(
	  Source = Source,
	  Time = Time,
    Obj1_ID = Object1_ID,
    Obj1_type = Object1_Type,
    Obj1_Dir = Obj1_Direction,
    Obj1_speed_kmh = Max_Speed_Obj1_mps,
    Obj1_frames = Obj1_Frames_Observed,
	  Obj1_duration_s = Obj1_Observed_Duration_s,
	  Obj1_duration_hhmmss = Obj1_Observed_Duration_hhmmss,
    Obj2_ID = Object2_ID,
    Obj2_type = Object2_Type,
    Obj2_Dir = Obj2_Direction,
    Obj2_speed_kmh = Max_Speed_Obj2_mps,
	  Obj2_frames = Obj2_Frames_Observed,
	  Obj2_duration_s = Obj2_Observed_Duration_s,
	  Obj2_duration_hhmmss = Obj2_Observed_Duration_hhmmss,
	  Road_User_Pair = Road_User_Pair,
    PET = Min_PET_s,
    TTC = Min_TTC_s,
    CS_mps = Max_ConflictingSpeed_mps,
    CS_kmh = Max_ConflictingSpeed_kmh,
	  PET_Severity = PET_Severity,
	  TTC_Severity = MinTTC_Severity,
	  CS_Severity = CS_Severity,
	  TTC_start = minTTC_window_start_ISO,
    TTC_end = minTTC_window_end_ISO,
    Conflict_type = Conflict_type,
    Intersection = Intersection,
    IntersectionNum = IntersectionNum,
    IntersectionDay = IntersectionDay,
    PET_Time = PET_EventTS_ISO,
	  Pair_Classification = Pair_Classification,
    TTC_status = minTTC_window_status,
	  Intersection_X = Intersection_X,
    Intersection_Y = Intersection_Y,
    Conflict_Lat = Conflict_Lat,
    Conflict_Lon = Conflict_Lon,
  ) |>
  # Change order
  select(
    Source, Time, Obj1_ID, Obj1_type, Obj1_Dir, Obj1_speed_kmh,
    Obj1_frames, Obj1_duration_s, Obj1_duration_hhmmss,
    Obj2_ID, Obj2_type, Obj2_Dir, Obj2_speed_kmh,
    Obj2_frames, Obj2_duration_s, Obj2_duration_hhmmss,
    Road_User_Pair, PET, TTC, CS_mps, CS_kmh,
    PET_Severity, TTC_Severity, CS_Severity,
    TTC_start, TTC_end, Conflict_type,
    Intersection, IntersectionNum, IntersectionDay,
    Pair_Classification, TTC_status, Intersection_X, Intersection_Y,
    Conflict_Lat, Conflict_Lon,
    everything()
  )
  
```

       
*"Elapsed_hhmmss"*                
**"PET_EventTS_ISO"**               
**"Object1_Type"**
 **"Obj1_Direction"**
 "Obj1_Frames_Observed"
 "Obj1_Observed_Duration_s"      
 "Obj1_Observed_Duration_hhmmss" 
 "Object2_ID"                   
"Object2_Type"                  
"Obj2_Direction"                
"Obj2_Frames_Observed"          
"Obj2_Observed_Duration_s"      
"Obj2_Observed_Duration_hhmmss"
"Road_User_Pair"                
"Pair_Classification"           
"Min_PET_s"                     
"PET_Severity"                  
"Intersection_X"               
"Intersection_Y"                
"Min_TTC_s"                     
"MinTTC_Severity"               
"minTTC_window_start_ISO"       
"minTTC_window_end_ISO"        
"minTTC_window_status"          
"Max_Speed_Obj1_mps"            
"Max_Speed_Obj2_mps"            
"Max_ConflictingSpeed_mps"      
"CS_Severity"                  
"Conflict_Lat"                  
"Conflict_Lon"                  
"Entry_Obj1_ISO"                
"Exit_Obj1_ISO"                 
"Entry_Obj2_ISO"               
"Exit_Obj2_ISO"                 
"Obj1_FirstTS"                  
"Obj1_LastTS"                   
"Obj2_FirstTS"                  
"Obj2_LastTS"                  
"Method"                        
"Exclusion_Debug"               
"Conflict_type"                 
"Time"                          
"Intersection"                 
"IntersectionNum"               
"IntersectionDay"               
"PET_Group"                    


```r title:"TITLE"

conflict_counts <- dfl |>
  group_by(Intersection) |>
  summarise(IntNum = mean(as.numeric(IntersectionNum)) , conflictCount = n()) |>           # Get counts from dfl
  left_join(recording_duration, by = "Intersection") |> # Bring in max_time from recording_duration
  mutate(conflRate = conflictCount / n*1000)
conflict_counts

```





### Save csv

```r title:"TITLE"
write.csv(df_Name, file = "DataRecord/df_Name.csv", row.names = TRUE)

```
