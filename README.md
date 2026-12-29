NavRaksha – Magnetic Fingerprint Navigation for GPS-Denied Environments

Track: Navigation Without GPS
Domain: Deep Tech | Aerospace | Navigation | Signal Processing

1. Problem Statement

Modern aircraft navigation systems heavily depend on Global Navigation Satellite Systems (GNSS), including GPS. However, satellite signals can become unavailable due to jamming, spoofing, or signal obstruction.

When GPS becomes unreliable, aircraft need an alternative method to estimate their position and continue navigating safely.

NavRaksha explores an alternative navigation approach using Earth's magnetic-field variations and inertial sensor measurements.

2. Proposed Solution

NavRaksha is a proposed GPS-independent navigation system that uses magnetic-field fingerprints to estimate an aircraft's position.

The system aims to:

- Analyse magnetic-field measurements collected during flight.
- Identify distinctive magnetic patterns associated with geographical locations.
- Compare incoming magnetic measurements against reference magnetic-field data.
- Use inertial measurements to support short-term movement estimation.
- Estimate position without depending on live GPS signals.

Our goal is to investigate whether magnetic-field matching can provide useful positioning information in GPS-denied environments.

3. Core Technology

The proposed system explores the following technologies:

- Magnetometer: Measures magnetic-field strength and direction.
- IMU (Inertial Measurement Unit): Measures acceleration and angular velocity.
- Magnetic Fingerprinting: Identifies location-related magnetic patterns.
- Signal Processing: Filters noise and processes magnetic measurements.
- Position Estimation: Matches measured magnetic signatures against reference data.
- Sensor Fusion: Combines magnetic and inertial information.

4. System Architecture

The proposed workflow is:

1. Public magnetic-field flight data is collected.
2. The magnetic measurements are cleaned and preprocessed.
3. A reference magnetic fingerprint database is developed.
4. New magnetic measurements are compared with reference patterns.
5. Inertial measurements support movement estimation.
6. A position-estimation algorithm calculates the most likely location.
7. Estimated positions are compared against ground-truth positions for evaluation.

5. Proposed Workflow

Public Flight Data
        |
        v
Magnetic Field Measurements
        |
        v
Data Preprocessing
        |
        v
Magnetic Fingerprint Database
        |
        v
Pattern Matching Algorithm
        |
        +------ IMU Measurements
        |               |
        v               v
        Sensor Fusion
              |
              v
      Position Estimation
              |
              v
      GPS-Denied Navigation
              |
              v
       Accuracy Evaluation

6. Dataset and Research

The project will investigate publicly available magnetic-field flight datasets.

The data will be examined for:

- Magnetic-field measurements.
- Flight trajectory information.
- Reference position information.
- Measurement noise and variations.

Dataset source: To be selected and documented after research.

Only verified public datasets will be used, and their sources will be acknowledged.

7. Development Plan

Our planned development stages are:

Phase 1 – Research

- Understand magnetic navigation.
- Study GPS-denied navigation techniques.
- Explore available public flight datasets.

Phase 2 – Data Processing

- Load and analyse flight data.
- Process magnetic measurements.
- Identify useful magnetic patterns.

Phase 3 – Algorithm Development

- Develop a magnetic fingerprint matching method.
- Explore inertial sensor integration.
- Estimate positions without using GPS as an input.

Phase 4 – Testing and Evaluation

- Compare estimated positions with reference positions.
- Measure positioning error.
- Evaluate performance under simulated GPS-denied conditions.

8. Expected Outcomes

The intended proof of concept is expected to demonstrate:

- Magnetic-field-based position estimation.
- Navigation analysis without live GPS input.
- Integration of magnetic and inertial measurements.
- Positioning accuracy evaluation using reference flight data.

Actual performance will be reported after testing.

9. Technology Stack

Proposed tools and technologies:

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook
- Public magnetic-field flight datasets

Additional tools will be selected based on the dataset and challenge requirements.

10. Current Project Status

Status: Research and Concept Development

The repository currently documents the proposed architecture, research direction, and development plan.

The working algorithm, dataset integration, and experimental results are yet to be developed and validated.

All pre-hackathon work will be declared according to the competition rules.

11. Future Scope

- Improved magnetic fingerprint matching.
- More robust inertial and magnetic sensor fusion.
- Real-time position estimation.
- Evaluation on different flight trajectories.
- Exploration of practical aerospace navigation applications.

12. Project Vision

NavRaksha aims to explore a reliable alternative to satellite-dependent navigation by using Earth's magnetic field as a source of positioning information.

When GPS goes silent, navigation should not stop.

---
