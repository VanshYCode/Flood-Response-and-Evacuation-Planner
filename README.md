# Flood Response and Evacuation Planner

Explore how flooded roads change evacuation routes in **Velachery, Chennai**. This Streamlit dashboard compares a Deep Q-Network (DQN) routing policy with a reference policy across four simulated flood scenarios. You can trace individual routes on a map, compare travel distance and flood exposure, and download the records behind each chart.

## Try it locally

Use Python 3.11 as a starting point. Open a terminal in the cloned repository and run

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# On macOS or Linux use source .venv/bin/activate instead
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local URL printed by Streamlit, usually http://localhost:8501. The evaluation files are included. The interactive map needs internet access for Leaflet and OpenStreetMap tiles.

## Explore a scenario

1. Select **Localized urban flooding** in the sidebar. Compare the two policies using mean distance, steps, flood exposure, computation time or success rate.
2. Select a route policy and episode on the map. Blue represents DQN and green represents the reference policy. Examine the route alongside the road network and historical flood points.
3. Switch to **Severe monsoon inundation**. Check the episode records for disconnected routes before comparing distances. A shorter path can also mean the episode ended early.
4. Download the scenario metrics or filtered episode results as CSV. The preparedness tools also let you save a shelter checklist and prepare an assistance note. Downloading a note does not dispatch a request.

## Recorded scenarios

| Scenario | Affected road edges | Closed edges | Disconnected episodes per policy |
|---|---:|---:|---:|
| Normal / dry baseline | 14 | 0 | 0 of 3 |
| Localized urban flooding | 115 | 29 | 0 of 3 |
| Severe monsoon inundation | 303 | 130 | 2 of 3 |
| Evacuation-corridor disruption | 202 | 87 | 2 of 3 |

The [summary table](scenario_metrics.csv) covers **24 episodes** across four scenarios, two policies and three runs per combination. The corridor scenario targets a major route. Despite fewer closures than the monsoon scenario, it recorded the same number of disconnected episodes. Use the [episode records](scenario_episode_results.csv) to examine individual outcomes.

## How it works

A DQN estimates the value of candidate actions from a state. In this study, the question is how a learned routing policy behaves as road availability and exposure change. The dashboard reads saved evaluations for `dqn` and `safe_reference`. Changing the scenario filters the recorded runs. Training and live route computation are outside this app.

| File | Role |
|---|---|
| [app.py](app.py) | Streamlit interface, pandas filtering, charts, Leaflet map and exports |
| [scenario_configuration.csv](scenario_configuration.csv) | Severity, affected and closed fractions, historical risk weights |
| [scenario_metrics.csv](scenario_metrics.csv) | Policy averages and success and disconnection rates |
| [scenario_episode_results.csv](scenario_episode_results.csv) | Individual run outcomes |
| [scenario_paths.json](scenario_paths.json) | Recorded routes by scenario, policy and episode |
| [road_nodes.csv](road_nodes.csv) and [roads.geojson](roads.geojson) | Road coordinates and network geometry |
| [historical_flood_points.geojson](historical_flood_points.geojson) | Historical flood locations for the map |
| [requirements.txt](requirements.txt) | Streamlit and pandas dependencies |

Keep the seven data files together beside `app.py`. If you use a `member4_dashboard_data/` directory, the app checks that directory first.

## Deploy

In [Streamlit Community Cloud](https://share.streamlit.io/), create an app from this GitHub repository, select the `main` branch and set the entry point to `app.py`.

This is a simulation for studying routing decisions. For an active flood, follow current local emergency guidance. Map tiles © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
