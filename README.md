## strava2garmin

### Description
Downloads Cycling Virtual Rides and Rides from Strava and adds Garmin device info: manufacturer (garmin) and product (fr955).
It makes those files compatible with Garmin's training features.

### Compatibility
Works with:
- Virtual Rides (BikeTerra, MyWhoosh, Rouvy, etc.)
- Rides (iGPSPORT bike computer)

**Note:** Zwift activities are skipped because they are natively compatible with Garmin Connect.

### Usage
1. Create a [Strava API application](https://developers.strava.com/docs/getting-started/#account). **Note:** Strava API access requires a Strava premium subscription.
2. To authenticate with Strava and Garmin, create environment variables or `.env` file with content from `.env.example` file in the `app` folder.
3. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and run `uv sync` to install the dependencies (Python 3.11+).
##### Manual
4. Run `uv run python app/sync.py`
##### Docker
Only Docker is needed, steps 3 and 4 above can be skipped.
1. Authorize Strava and log in to Garmin once. Open the printed link and approve, the setup continues by itself.
   ```bash
   docker compose run --rm -it -p 127.0.0.1:5080:5080 strava2garmin python authenticate.py
   ```
2. Start the service. It synchronizes activities every hour.
   ```bash
   docker compose up -d
   ```

All matching activities will automatically be uploaded to Garmin Connect (Be aware, if you already had uploaded 
activity manually, a duplicate may be created!)

### Configuration
In `app/utils/config.py` you can change the default values for activity count and file paths.
