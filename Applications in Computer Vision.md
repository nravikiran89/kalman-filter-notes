---
tags: [kalman-filter, computer-vision, applications]
---

# Applications in Computer Vision

*Part of the [[Kalman Filter MOC|Kalman Filter Map of Content]]. Ties together
[[Multivariate Kalman Filter]] and [[Extended Kalman Filter]] with real use cases.*

## 1. Object Tracking (e.g. SORT / DeepSORT-style trackers)

A detector (e.g. YOLO) gives noisy bounding boxes per frame, but detections can be jittery,
partially occluded, or missing entirely for a frame or two. A Kalman filter:

- **State**: bounding box center, size, and their velocities
- **Predict**: assume roughly constant velocity between frames (see the $F$ matrix in
  [[Multivariate Kalman Filter]])
- **Update**: correct the predicted box using the detector's noisy output for that frame
- **Missed detections**: exactly the sensor-dropout case from [[Worked Example]] step 3 —
  the tracker keeps predicting forward with growing uncertainty until a detection
  reappears, giving smooth tracking through brief occlusions instead of losing the object.

This is precisely why Kalman filters (not just raw per-frame detections) underlie most
multi-object tracking pipelines: they turn a jittery, sometimes-missing signal into a smooth
trajectory with velocity estimates "for free."

## 2. Visual-Inertial Odometry / SLAM

Combining a camera (bearing/feature measurements — nonlinear, hence [[Extended Kalman Filter|EKF]])
with an IMU (accelerometer/gyroscope — high-rate but drifts over time) is a textbook sensor
fusion problem:

- IMU integration is like the *predict* step: fast, always available, but accumulates drift
  (like odometry drifting in the [[Intuition]] GPS analogy).
- Camera feature matches / landmark observations are like the *update* step: slower, noisier
  per-frame, but drift-free — they anchor the drifting IMU estimate back to reality.
- Because camera projection is nonlinear, this is normally an EKF (or Unscented KF) over a
  state that includes pose, velocity, and sometimes IMU bias terms.

## 3. GPS Dropout in Autonomous Vehicles

Directly matches the [[Predict-Update Cycle]] dropout scenario: when GPS signal is lost
(tunnels, urban canyons), the filter keeps predicting from wheel odometry / IMU alone.
Uncertainty grows steadily (as in [[Worked Example]]) until GPS reacquires and sharply
corrects the accumulated drift.

## 4. Keypoint / Landmark Smoothing

Raw keypoint detections (e.g. facial landmarks, pose-estimation joints) are noisy and can
jitter frame-to-frame even when the underlying motion is smooth. Running each keypoint
through a small Kalman filter (position + velocity state) is a common, cheap way to smooth
jitter without introducing the lag that a simple moving-average filter would.

## 5. Why Not Just Smooth With a Moving Average?

A moving average treats all recent measurements as equally trustworthy and has no notion of
a motion model — it lags behind fast motion and doesn't get better when a specific sensor
frame is confidently accurate. The Kalman filter's adaptive [[Kalman Gain|gain]] means it can
snap quickly to a highly confident measurement while smoothing through noisy ones, and it
degrades gracefully during dropouts instead of just holding or freezing the last average.

## Related Notes

- [[Multivariate Kalman Filter]] — the state/covariance setup behind bounding-box tracking
- [[Extended Kalman Filter]] — required once camera projection or rotation enters the model
- [[Worked Example]] — the numeric dropout example referenced above
- [[Intuition]] — the GPS + odometry analogy referenced above
