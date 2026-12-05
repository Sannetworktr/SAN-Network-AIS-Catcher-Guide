# SAN Network: AIS-catcher

## Connect, verify and claim

1. Open [Feed Data](https://www.sannetwork.net/join?lang=en#data-feed) and choose the AIS card, or open [Stations](https://www.sannetwork.net/member?lang=en&service=ais#stations) directly. Sign in to your SAN account.
2. Name the receiver, choose the applicable receiver or setup option, accept the Data Supply Declaration, and create the sending connection. Apply the generated setup on your receiver and keep your existing feed destinations. Create a separate connection for each receiver and data type.
3. After SAN accepts the first real upload for that connection, select **Claim this station**. Save the station country, coordinates, height above mean sea level, receiver and system. Repeat for each station you want to connect.
4. The Stations map opens at country scale and shows each claimed station as a red ring at its registered location. The map displays station centres, while aircraft, vessels and other observations are available in their respective views.


Share your own AIS receiver with SAN while keeping all existing destinations. This guide uses AIS-catcher native HTTP JSON and the SAN Docker adapter, not raw NMEA sent to an invented SAN port.

## Create a station

At https://www.sannetwork.net/member?lang=en#stations choose Add station, select AIS, enter a name and accept the Data Supply Declaration. Each physical receiver needs a separate connection/key. Save the generated AIS sending key privately.

## Adapter setup

Clone the maintained adapter repository:

```sh
git clone https://github.com/Sannetworktr/san-network-docker-feeders.git
cd san-network-docker-feeders
mkdir -p secrets
chmod 700 secrets
touch secrets/ais.key
chmod 600 secrets/ais.key
```

Paste the AIS key into secrets/ais.key using a local editor. Do not put keys in Compose YAML, screenshots, GitHub or command arguments. The adapter runs as UID 65532 and must read the mounted secret; ordinary Compose uses file-backed secrets. Keep the parent directory private and set the key file readable inside that mount as described in the maintained adapter README.

Create .env with the existing network used by AIS-catcher:

```text
RECEIVER_NETWORK=your_receiver_project_default
```

Do not remove or recreate the receiver network. Start only the AIS adapter:

```sh
docker compose --profile ais config --quiet
docker compose --profile ais up -d --build san-ais
```

Append this additional HTTP output to your existing AIS-catcher arguments:

```text
-H http://san-ais:8088/ais interval 15
```

Keep every existing input, SDR and output option. AIS-catcher and san-ais must share RECEIVER_NETWORK; no public host port is required. Recreate only your AIS-catcher service using its own Compose project and actual service name. This briefly interrupts reception.

For docker-shipfeeder or another managed wrapper, use its supported extra HTTP-output configuration. Do not replace its generated command or guess an environment variable. Check the effective AIS-catcher command for the additional -H output.

Data path: antenna -> existing AIS-catcher -> local HTTP JSON -> san-ais adapter -> HTTPS https://ingest.sannetwork.net/api/contribute/ais.

## Verify and claim

```sh
docker compose logs --tail=50 san-ais
```

Look for an accepted log with a positive count, then check the station Last received time in SAN. Local HTTP 202 or queued_positions alone does not prove upstream acceptance. After the first accepted positions, select and claim that station with its coordinates and equipment.

401/403: check the correct active AIS inbound key and allowed IPs. 429: honour the server retry delay. No positions: check fresh AIS position messages, receiver-network access and adapter logs. Static-only messages do not produce fresh positions.

## Remove only the SAN addition

Stop san-ais and remove its additional -H output from AIS-catcher. Keep all other network destinations. Revoke only the corresponding SAN key if desired.

Maintained adapter, Compose files and exact secret permissions: https://github.com/Sannetworktr/san-network-docker-feeders

Official AIS-catcher HTTP output: https://docs.aiscatcher.org/configuration/output/HTTP/

Support: https://forum.sannetwork.net/

Updated 3 December 2026. Adapter tests use loopback fixtures; verify your actual installation with accepted data.
