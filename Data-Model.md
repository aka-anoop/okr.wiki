```mermaid
erDiagram
    %% TEAMS
    Team ||--|{ Team_Members : "has many"
    
    %% OKR STRUCTURE
    OKR_Cycle ||--|{ Objective : "has many"
    Objective ||--|{ Key_Result : "has many"
    Key_Result ||--|{ Key_Result_Update : "has many"
    Key_Result ||--|{ Initiative : "has many"
    Initiative ||--|{ Initiative_Update : "has many"

    %% CASCADING
    Key_Result ||--|{ Objective : "cascades to"  
    %% derived_from_key_result

    %% TEAM references in each doctype
    Objective }|--|| Team : "assigned to (team)"
    Key_Result }|--|| Team : "assigned to (team)"
    Initiative }|--|| Team : "assigned to (team)"

    %% DocType Definitions
    Team {
        string team_name
        link team_lead
        text description
    }

    Objective {
        string objective_name
        link okr_cycle
        link team
        link owner
        string priority
        string status
        text description
    }

    Key_Result {
        string kr_title
        link objective
        link team
        link owner
        string kr_type
        float target_value
        float current_value
        bool is_done
        string status
        text description
    }

    Initiative {
        string initiative_name
        link key_result
        link team
        link owner
        date start_date
        date end_date
        string status
        text description
    }

    Key_Result_Update {
        link key_result
        date week_start
        date week_end
        float current_value
        string update_status
        text remarks
        link owner
    }

    Initiative_Update {
        link initiative
        date week_start
        date week_end
        string status
        text description_of_progress
        link owner
    }
```