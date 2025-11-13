## Summary

This PR introduces the urban apiary management smart contract for coordinating hive monitoring, beekeeper collaboration, honey production tracking, knowledge sharing, and pollinator conservation programs.

## Changes

### New Contract: urban-apiary-manager.clar

A comprehensive 471-line Clarity smart contract that manages the complete urban beekeeping ecosystem.

**Key Features:**

- **Beekeeper Management**: Registration with verification workflow, experience tracking, and reputation scoring
- **Hive Registry**: Complete hive tracking with location data, health monitoring, and ownership records
- **IoT Integration**: Sensor data recording system for real-time hive monitoring
- **Production Tracking**: Honey harvest records with quality grading and distribution management
- **Knowledge Base**: Community-curated beekeeping guides with upvoting system
- **Conservation Programs**: Event organization for pollinator education and habitat protection
- **Platform Administration**: System-wide controls and comprehensive statistics

**Data Structures:**

- Beekeeper profiles with verification status and reputation scores
- Hive records with health metrics and inspection history
- IoT sensor data with timestamps and status tracking
- Honey production records with quality grades and distribution status
- Distribution records linking production to recipients
- Knowledge articles with community engagement metrics
- Conservation events with participant tracking and attendance

**Public Functions:**

- `register-beekeeper`: Onboard new urban beekeepers
- `verify-beekeeper`: Platform verification for beekeepers
- `register-hive`: Add new urban hives to the network
- `update-hive-health`: Record hive health assessments
- `record-sensor-data`: Log IoT sensor readings
- `record-production`: Document honey harvests
- `distribute-honey`: Track honey distribution to recipients
- `publish-knowledge`: Share beekeeping expertise with community
- `upvote-knowledge`: Community curation of valuable content
- `create-conservation-event`: Organize pollinator education programs
- `register-for-event`: Sign up for conservation activities
- `confirm-attendance`: Verify event participation

**Read-Only Functions:**

- Comprehensive data retrieval for all entities
- Platform-wide statistics dashboard
- Sensor data querying by hive and type
- Distribution tracking and verification

## Technical Details

- **Contract Size**: 471 lines of Clarity code
- **Error Handling**: Robust error codes for all failure scenarios
- **Access Control**: Multi-level permissions for beekeepers, hive owners, and platform administrators
- **Data Validation**: Input validation and authorization checks throughout
- **Health Scoring**: Private function for automated hive health calculations

## Testing

Contract passes `clarinet check` with syntax validation complete.

## Impact

This contract enables sustainable urban beekeeping through:
- Transparent hive ownership and management records
- Community-driven knowledge sharing
- Verified honey production and distribution tracking
- Coordinated pollinator conservation efforts
- Real-time hive health monitoring integration
- Educational program coordination
