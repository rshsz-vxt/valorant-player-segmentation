# Valorant Playstyle Clustering

A K-Means clustering notebook that segments 150 Valorant player profiles into playstyles based on Average Combat Score (ACS) and Headshot Percentage (HS%).

## Files

- `kmeans_clustering.ipynb` - full workflow from data inspection to cluster visualization
- `valorant_stats.csv` - synthetic dataset with 150 rows and 2 numeric features (`ACS`, `Headshot_Percentage`)

## Approach

1. **Inspection and Plotting:** Loaded the CSV with `pandas` and plotted the raw feature distribution to check for natural groupings.
2. **Feature Scaling:** Applied `MinMaxScaler` so both features sit on a 0 to 1 scale. Without scaling, `ACS` (up to ~360) would outweigh `Headshot_Percentage` (under ~40) in Euclidean distance calculations.
3. **Selecting k:** Evaluated `k = 1` through `10` using inertia (elbow method) and verified the choice with `silhouette_score`. The inertia curve bends clearly at `k = 3`.
4. **Final Model:** Trained `KMeans(n_clusters=3, random_state=42, n_init=10)` for reproducible results, inverse-transformed the centroids back to the original scale, and plotted each group.

## Results (k = 3)

| Cluster | Avg ACS | Avg HS% | Profile |
| :--- | :---: | :---: | :--- |
| 0 | 210.0 | 28.8% | Tactical / precision players with disciplined crosshair placement |
| 1 | 148.2 | 9.9% | Newer or developing players still building core aim and positioning |
| 2 | 297.0 | 21.6% | Aggressive entry fraggers taking high-volume duels |

## Running Locally

Keep the notebook and CSV in the same directory so the relative file path works without changes.

```bash
git clone [https://github.com/](https://github.com/)<your-username>/<repo-name>.git
