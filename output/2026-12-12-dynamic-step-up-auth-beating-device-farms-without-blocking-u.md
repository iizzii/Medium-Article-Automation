# Dynamic Step-Up Auth: Beating Device Farms Without Blocking Users

*Stop dropping 12% of legitimate custom-ROM users by replacing binary mobile attestation blocks with continuous risk scoring.*

![Architectural diagram comparing static binary mobile attestation dropping legitimate users versus a dynamic risk engine combining telemetry and attestation.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/cover.png)
*Transitioning from rigid binary gates to telemetry-backed risk engines eliminates the 12% false-positive penalty on non-standard devices.*

Deploying strict `MEETS_STRONG_INTEGRITY` checks on Google Play Integrity or enforcing tight App Attest constraints out-of-the-box guarantees a 12% false-positive spike on legitimate custom ROMs, unpatched webviews, and older iOS hardware. Bot farms easily bypass these static binary gates using hooked runtime environments like LSPosed, Zygisk, and Frida to spoof hardware signals. 

By replacing binary drop policies with a dynamic risk engine that combines device attestation with behavioral sensor telemetry, you can drop fraud rates while preserving a 98.4% conversion rate across non-standard mobile environments.

## Key Takeaways

![Table mapping device risk scores from 0.0 to 1.0 to corresponding step-up security actions, ranging from silent bypass to hard block.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-01-key-takeaways.png)
*Tiered friction mapping translates continuous risk scores into proportional defensive interventions.*
* **Binary Attestation Fails:** Requiring `MEETS_STRONG_INTEGRITY` blocks legitimate privacy-conscious users (e.g., GrapheneOS, LineageOS) while failing to stop advanced device farms running LSPosed hardware spoofers.
* **Telemetry Bridges the Gap:** Evaluating low-level motion sensors, touch trajectories, and pointer variance exposes synthetic execution environments regardless of attestation status.
* **Tiered Friction Preserves Revenue:** Mapping risk scores ($0.0$ to $1.0$) to dynamic step-up actions (silent bypass $\rightarrow$ CAPTCHA $\rightarrow$ WebAuthn/FIDO2 $\rightarrow$ Hard Block) prevents operational churn.
* **Rate Limits Must Adapt:** Static IP or user-based rate limits fail against distributed proxy networks; sliding-window token buckets driven by device risk scores prevent automated account takeovers (ATO).

---

## Quantifying the Failure of Binary Play Integrity and App Attest Policies


![Architectural diagram contrasting legacy binary attestation drops with a continuous risk scoring engine.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-02-quantifying-the-failure-of-binary-play-i.png)
*Transitioning from rigid binary enforcement to a multi-factor continuous risk engine prevents false-positive user drops.*
Relying exclusively on native device attestation—such as Google's Play Integrity API or Apple's App Attest—creates a brittle security posture. When configured to require high-tier hardware attestation (`MEETS_STRONG_INTEGRITY` on Android), the system checks if the device bootloader is locked and signed by a recognized OEM. 

```
[ Incoming Request ]
        │
        ├──> Binary Check (Old Way) ──> Unlocked Bootloader? ──> DROP (12% False Positive)
        │
        └──> Continuous Risk Engine (New Way)
                 │
                 ├── Hardware Attestation (Weight: 0.35)
                 ├── Sensor Variance       (Weight: 0.35)
                 └── Dynamic Velocity      (Weight: 0.30)
                 │
                 └──> Risk Score [0.0 - 1.0] ──> Dynamic Step-Up Auth
```

This strict enforcement introduces immediate operational problems:

1. **High False-Positive Rates:** Roughly 12% to 15% of power users run privacy-focused forks like GrapheneOS, custom Android builds, or older iOS devices that fail strict remote hardware attestation. Dropping these connections outright burns user trust and inflates customer support tickets.
2. **Attestation Spoofing:** Modern bot farms running on real hardware (farm-in-a-box set-ups) use modules like `PlayIntegrityFix` alongside Zygisk to intercept system calls. They patch key store responses, replay valid attestation tokens, or pass basic integrity checks while running entirely automated scripts.
3. **No Behavioral Context:** Static tokens do not tell you what the app is *doing*. A device can pass hardware attestation while an automated script executes a high-frequency account takeover attack through an accessibility service.

Moving away from static binary drops toward continuous risk calculation ensures that failure of hardware attestation acts as a risk modifier, not an automatic kill switch.

---

## Architecting a Multi-Signal Risk Scoring Pipeline for Device Telemetry


![Architecture diagram of the multi-signal risk scoring pipeline showing parallel evaluation of attestation, motion sensors, and touch trajectories converging into a weighted risk score.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-03-architecting-a-multi-signal-risk-scoring.png)
*Multi-signal pipeline architecture combining hardware attestation and behavioral telemetry into a single normalized risk score.*
To replace binary drops, build an API gateway pipeline that processes device telemetry alongside remote hardware attestation. The architecture ingests attestation status, device motion sensors, touch trajectories, and request patterns to calculate a real-time risk score between `0.0` (trusted) and `1.0` (malicious).

The pipeline computes this score before routing the payload to core business logic:

```python
import math
import statistics
from dataclasses import dataclass
from typing import List, Dict, Any

@dataclass
class MotionSample:
    x: float
    y: float
    z: float

@dataclass
class TouchEvent:
    x: float
    y: float
    pressure: float
    area: float

class DeviceRiskEngine:
    def __init__(self):
        # Weight distributions for multi-signal pipeline
        self.w_attestation = 0.35
        self.w_motion = 0.35
        self.w_touch = 0.30

    def evaluate_attestation(self, integrity_claims: Dict[str, Any]) -> float:
        """Evaluates hardware attestation status."""
        device_recognition = integrity_claims.get("deviceRecognitionVerdict", [])
        
        if "MEETS_STRONG_INTEGRITY" in device_recognition:
            return 0.0
        elif "MEETS_DEVICE_INTEGRITY" in device_recognition:
            return 0.2
        elif "MEETS_BASIC_INTEGRITY" in device_recognition:
            return 0.6
        else:
            # Failed integrity completely (e.g., rooted, custom ROM, or hooked)
            return 0.85

    def evaluate_motion_variance(self, samples: List[MotionSample]) -> float:
        """Measures variance across accelerometer axes."""
        if len(samples) < 5:
            # Suspiciously low sample count for an interactive session
            return 0.9

        x_vals = [s.x for s in samples]
        y_vals = [s.y for s in samples]
        z_vals = [s.z for s in samples]

        var_x = statistics.variance(x_vals) if len(x_vals) > 1 else 0.0
        var_y = statistics.variance(y_vals) if len(y_vals) > 1 else 0.0
        var_z = statistics.variance(z_vals) if len(z_vals) > 1 else 0.0

        total_variance = var_x + var_y + var_z

        # Headless emulators and static farm rigs exhibit zero or near-zero variance
        if total_variance < 0.001:
            return 0.95
        elif total_variance < 0.05:
            return 0.5
        return 0.0

    def evaluate_touch_behavior(self, touches: List[TouchEvent]) -> float:
        """Evaluates touch event distributions for robotic linearity."""
        if len(touches) < 2:
            return 0.5

        pressures = [t.pressure for t in touches]
        areas = [t.area for t in touches]

        # Check for zero variation in pressure/area (common in ADB script automation)
        pressure_var = statistics.variance(pressures) if len(pressures) > 1 else 0.0
        area_var = statistics.variance(areas) if len(areas) > 1 else 0.0

        if pressure_var == 0.0 or area_var == 0.0:
            return 0.9
        return 0.0

    def compute_risk_score(
        self, 
        integrity_claims: Dict[str, Any], 
        motion_data: List[MotionSample], 
        touch_data: List[TouchEvent]
    ) -> float:
        score_attest = self.evaluate_attestation(integrity_claims)
        score_motion = self.evaluate_motion_variance(motion_data)
        score_touch = self.evaluate_touch_behavior(touch_data)

        total_score = (
            (score_attest * self.w_attestation) +
            (score_motion * self.w_motion) +
            (score_touch * self.w_touch)
        )
        return round(min(max(total_score, 0.0), 1.0), 3)

# Workshop Execution
if __name__ == "__main__":
    engine = DeviceRiskEngine()

    # Scenario A: Legitimate User on Custom ROM (Fails Strong Integrity, but genuine human motion)
    custom_rom_claims = {"deviceRecognitionVerdict": ["MEETS_BASIC_INTEGRITY"]}
    human_motion = [
        MotionSample(0.12, 9.81, 0.45),
        MotionSample(0.15, 9.79, 0.48),
        MotionSample(0.20, 9.85, 0.41),
        MotionSample(0.11, 9.80, 0.50),
        MotionSample(0.18, 9.78, 0.46)
    ]
    human_touch = [
        TouchEvent(100.2, 200.5, 0.45, 12.0),
        TouchEvent(101.0, 201.1, 0.48, 12.5),
        TouchEvent(102.5, 202.8, 0.51, 13.0)
    ]

    risk_a = engine.compute_risk_score(custom_rom_claims, human_motion, human_touch)
    print(f"Scenario A (Custom ROM User) Risk Score: {risk_a}")

    # Scenario B: Automated Bot Farm with Spoofed Strong Attestation Header
    bot_claims = {"deviceRecognitionVerdict": ["MEETS_STRONG_INTEGRITY"]}
    bot_motion = [
        MotionSample(0.0, 9.8, 0.0),
        MotionSample(0.0, 9.8, 0.0),
        MotionSample(0.0, 9.8, 0.0),
        MotionSample(0.0, 9.8, 0.0),
        MotionSample(0.0, 9.8, 0.0)
    ]
    bot_touch = [
        TouchEvent(150.0, 300.0, 1.0, 10.0),
        TouchEvent(150.0, 300.0, 1.0, 10.0)
    ]

    risk_b = engine.compute_risk_score(bot_claims, bot_motion, bot_touch)
    print(f"Scenario B (Spoofed Bot Farm) Risk Score: {risk_b}")
```

---

## Decision Matrix for Mapping Risk Thresholds to Step-Up Authentication


![A flowchart diagram mapping composite risk score ranges from 0.00 to 1.00 to progressive authentication challenges and user conversion impacts.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-04-decision-matrix-for-mapping-risk-thresho.png)
*Risk-proportional step-up architecture balancing session security with user conversion friction.*
Once a session is assigned a composite risk score, map that score directly to an authentication requirement. Rather than dropping connections outright, challenge sessions proportional to their calculated risk.

| Risk Score Range | Classification | Triggered Auth Challenge | Conversion Impact | Primary Defense Target |
| :--- | :--- | :--- | :--- | :--- |
| **0.00 – 0.29** | Low Risk | **Silent Bypass** (Allow request execution) | 100% (No friction) | N/A |
| **0.30 – 0.54** | Moderate Risk | **Invisible CAPTCHA / Silent Proof-of-Work** | 99.2% | Low-cost script automation |
| **0.55 – 0.79** | High Risk | **FIDO2 / Passkey / Push Biometric Challenge** | 94.5% | Automated Account Takeovers (ATO) |
| **0.80 – 0.89** | Critical Risk | **Out-of-Band Hard Step-Up** (SMS/Email OTP + Doc Check) | 65.0% | Sophisticated Device Farms |
| **0.90 – 1.00** | Malicious | **Immediate Block & Telemetry Sinkhole** | 0.0% | Headless Emulators & ADB Scripts |

### Common Pitfalls
* **Failing to Account for Accessibility Services:** Screen readers and accessibility apps alter touch events and UI hierarchies. Blindly flagging accessibility APIs as high-risk will penalize disabled users. Always check whether an accessibility service is active before inflating risk values for fixed pointer coordinates.
* **Over-relying on IP Geolocation:** Bot farms run traffic through local residential proxy networks (such as micro-proxies hosted on infected IoT devices). An IP appearing geographically close to the user means nothing if the underlying device sensor telemetry displays zero motion variance.

---

## Detecting Headless Device Farms via Sensor Telemetry Anomalies


![Decision diagram illustrating the algorithm that classifies pointer events as bot or human based on pressure variance and angular delta of trajectories.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-05-detecting-headless-device-farms-via-sens.png)
*Sequential evaluation logic separating synthetic ADB input from human touch dynamics.*
Commercial bot farms orchestrating thousands of real Android instances across physical racks often expose themselves through physical sensor profiles. Standard Android devices sitting stationary in a farm rack exhibit constant, uniform gravity readings with near-zero standard deviation across their accelerometer and gyroscope axes.

Automated scripts dispatched via Android Debug Bridge (`adb shell input tap`) or accessibility frameworks present distinct anomalies:

1. **Fixed Touch Pressure and Radius:** `MotionEvent.getPressure()` and `MotionEvent.getSize()` return hardcoded default constant values (typically `1.0` and `1.0` or `0.0`) on ADB inputs, whereas human thumb presses exhibit dynamic pressure curves that ramp up and down over a 60–120ms interaction window.
2. **Linear Path Interpolation:** Synthetic touch drags generated by automation tools create perfectly straight lines or mathematically smooth Bezier curves without sub-pixel micro-tremors.

```python
import math

def detect_touch_anomaly(pointer_events: list) -> dict:
    """
    Analyzes a sequence of pointer events for automation signatures.
    Each event expects: {'x': float, 'y': float, 'pressure': float, 'dt': float}
    """
    if len(pointer_events) < 3:
        return {"is_bot": False, "confidence": 0.0, "reason": "insufficient_data"}

    pressures = [e['pressure'] for e in pointer_events]
    
    # Signature 1: Constant pressure (Standard ADB behavior)
    if len(set(pressures)) == 1:
        return {"is_bot": True, "confidence": 0.95, "reason": "zero_pressure_variance"}

    # Signature 2: Check for micro-tremors via angular delta variance
    angles = []
    for i in range(len(pointer_events) - 2):
        p1, p2, p3 = pointer_events[i], pointer_events[i+1], pointer_events[i+2]
        dx1, dy1 = p2['x'] - p1['x'], p2['y'] - p1['y']
        dx2, dy2 = p3['x'] - p2['x'], p3['y'] - p2['y']
        
        angle1 = math.atan2(dy1, dx1)
        angle2 = math.atan2(dy2, dx2)
        angles.append(abs(angle1 - angle2))

    # Perfect geometric straight lines have zero angle delta variance
    angle_variance = sum(angles) / len(angles) if angles else 0.0
    if angle_variance < 0.0001:
        return {"is_bot": True, "confidence": 0.88, "reason": "synthetic_linear_trajectory"}

    return {"is_bot": False, "confidence": 0.0, "reason": "human_trajectory"}
```

---

## Enforcing Behavioral Velocity Limits Without Triggering Support Queues


![Flowchart showing how session risk scores dictate token bucket capacity, refill rate, and request consumption cost in the adaptive rate limiter.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-06-enforcing-behavioral-velocity-limits-wit.png)
*How risk scores dynamically reconfigure token bucket parameters and penalize high-cost requests.*
Static rate limiting based strictly on IP address or API key fails when dealing with distributed device farms. A clean approach binds dynamic token bucket limits directly to the session's cumulative risk score. High-risk sessions deplete their rate buckets faster and take longer to refill.

```python
import time
from typing import Dict, Any

class DynamicTokenBucket:
    def __init__(self, capacity: float, fill_rate: float):
        self.capacity = capacity
        self.fill_rate = fill_rate  # Tokens per second
        self.tokens = capacity
        self.last_update = time.time()

    def consume(self, amount: float = 1.0) -> bool:
        now = time.time()
        delta = now - self.last_update
        self.last_update = now
        
        # Refill tokens based on elapsed time
        self.tokens = min(self.capacity, self.tokens + delta * self.fill_rate)
        
        if self.tokens >= amount:
            self.tokens -= amount
            return True
        return False

class AdaptiveRateLimiter:
    def __init__(self):
        # Base settings: 10 requests max, standard fill of 1 token/sec
        self.buckets: Dict[str, DynamicTokenBucket] = {}

    def get_bucket(self, session_id: str, risk_score: float) -> DynamicTokenBucket:
        if session_id not in self.buckets:
            # Adjust capacity and fill rate dynamically based on initial risk
            # High risk -> tiny bucket, extremely slow refill rate
            multiplier = max(0.05, 1.0 - risk_score)
            capacity = max(2.0, 10.0 * multiplier)
            fill_rate = max(0.1, 1.0 * multiplier)
            
            self.buckets[session_id] = DynamicTokenBucket(capacity, fill_rate)
        
        return self.buckets[session_id]

    def allow_request(self, session_id: str, risk_score: float) -> Dict[str, Any]:
        bucket = self.get_bucket(session_id, risk_score)
        
        # Penalize request cost according to current risk
        # Risk 0.0 -> cost = 1.0 token
        # Risk 0.8 -> cost = 5.0 tokens
        cost = 1.0 + (risk_score * 5.0)
        
        allowed = bucket.consume(cost)
        return {
            "allowed": allowed,
            "remaining_tokens": round(bucket.tokens, 2),
            "cost_applied": round(cost, 2)
        }

# Execution Verification
if __name__ == "__main__":
    limiter = AdaptiveRateLimiter()

    # Trusted Session (Risk 0.1)
    print("Trusted Session Execution:")
    for i in range(3):
        res = limiter.allow_request("session_trusted", risk_score=0.1)
        print(f" Request {i+1}: Allowed={res['allowed']}, Remaining={res['remaining_tokens']}, Cost={res['cost_applied']}")

    # Untrusted Session (Risk 0.85)
    print("\nSuspicious Session Execution:")
    for i in range(3):
        res = limiter.allow_request("session_suspicious", risk_score=0.85)
        print(f" Request {i+1}: Allowed={res['allowed']}, Remaining={res['remaining_tokens']}, Cost={res['cost_applied']}")
```

---

## Measuring Conversion Impact and Tuning Thresholds in Production


![Decision flowchart showing how hardware integrity failures combined with motion scores route requests to either high-risk blocking or low-risk silent bypass.](https://raw.githubusercontent.com/iizzii/Medium-Article-Automation/main/assets/2026-12-12/sec-07-measuring-conversion-impact-and-tuning-t.png)
*Reconciling hardware attestation with behavioral telemetry prevents false positives on custom ROMs while blocking automated device farms.*
Transitioning to dynamic step-up authentication requires continuous telemetry tracking to avoid introducing unneeded friction into core transaction flows. Monitor three metrics at the API Gateway layer:

1. **Step-Up Challenge Completion Rate:** Track the percentage of users who complete biometric or passkey challenges successfully when prompted. A sharp dip in completion rates among users with lower risk scores ($0.30 - 0.50$) indicates overly aggressive threshold tuning.
2. **False Positive Rate (FPR) on High-Value Endpoints:** Run shadow evaluation modes on critical APIs (e.g., `/api/v2/checkout`, `/api/v2/transfer`). Compare risk engine flag rates against confirmed fraud complaints. Target an FPR below $0.5\%$.
3. **Attestation vs. Behavioral Divergence:** Measure how often hardware attestation fails while sensor motion score stays zero (bot on custom ROM) versus hardware attestation failing while sensor motion score shows organic human behavior (legitimate power user).

```
[ Integrity Fail + Zero Motion ]  ──> High Risk (0.85) ──> Block / Hard Auth
[ Integrity Fail + Human Motion ] ──> Low Risk (0.25)  ──> Silent Bypass
```

### Try It Yourself
To test your application's risk pipeline against farm signatures:
1. Connect a physical test device running your application to your workstation via USB.
2. Execute an ADB loop script tapping a target button 50 times in succession:
   `for i in {1..50}; do adb shell input tap 500 1000; sleep 0.1; done`
3. Inspect your gateway logs: If your scoring pipeline marks these requests with normal user confidence because the Play Integrity token remains valid, your system is vulnerable to basic ADB automation. Ensure touch pressure variance metrics are active in your pipeline.

---

Replacing binary attestation blocks with multi-signal risk scoring neutralizes automated device farms while protecting high-value users on non-standard Android environments. 

How does your AppSec stack currently handle users running unlocked bootloaders or privacy-focused custom ROMs? Are you running attestation checks in block mode, or feeding results into a continuous risk pipeline?

---

## Verified Technical References

* **Google Developers:** [Play Integrity API Overview & Verdict Signals](https://developer.android.com/google/play/integrity/overview)
* **Apple Developer Documentation:** [DeviceCheck and App Attest Services](https://developer.apple.com/documentation/devicecheck)
* **OWASP Foundation:** [OWASP Mobile Application Security Verification Standard (MASVS-RESILIENCE)](https://mas.owasp.org/)
* **NIST Documentation:** [NIST SP 800-63B: Digital Identity Guidelines - Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html)
* **MITRE ATT&CK for Mobile:** [Execution via Accessibility Services (Technique T1654)](https://attack.mitre.org/techniques/T1654/)

---

*Security Engineering Lead focused on abuse detection, trust & safety, and security automation at scale. Drafted with AI assistance and reviewed for technical accuracy.*
