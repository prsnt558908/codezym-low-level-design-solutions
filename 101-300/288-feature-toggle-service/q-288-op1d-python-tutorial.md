# Design Feature Toggle Service in Python

#### Problem Statement
[https://codezym.com/question/288-feature-toggle-service](https://codezym.com/question/288-feature-toggle-service)

Store every feature in a hash map keyed by its name. Each entry is a small `Feature` object that knows its two rules and whether it is switched on. A feature is available only when the lookup finds it, it is enabled, and its own `allows` check passes. Every method is one map lookup, so each call runs in `O(1)` on average.

---

## Do We Need a Design Pattern?

A feature toggle service makes a few patterns sound natural.

- **Specification pattern**, where each rule (subscription, region) is its own object and rules are chained with `and`. That is a good fit when rules grow into dozens of combinable conditions. Here there are exactly two fixed rules, so a chain of rule objects is more code than the check itself.
- **Observer pattern**, to notify listeners when a flag flips. Nothing in this problem listens for changes, so it would be unused machinery.

Neither is optimal here. Keeping the rule check as one method on the `Feature` class puts the logic next to the data it reads, and the service stays a thin layer over a map. If more rule types arrive later, that method is the single place to change.

---

## The Rules That Matter

- A new feature starts **disabled**.
- An empty rule means "everyone is allowed". A non-empty rule must match the user's value exactly, and the comparison is case-sensitive.
- When both rules are present, the user must satisfy both.
- `enableFeature` and `disableFeature` return `true` for any existing feature, even if nothing changes.
- `addFeature` on an existing name returns `false` and leaves the old feature untouched.

---

## Approach 1: A List of Features

Keep every feature in a list and scan it to find a name.

```python
def isFeatureEnabled(self, featureName, userSubscription, userRegion):
    for feature in self.featureList:           # scan every stored feature
        if feature.name == featureName:
            return feature.enabled and feature.allows(userSubscription, userRegion)
    return False
```

### What Is the Problem?

Every call scans the whole list. With up to 100,000 features stored and many calls, that is `O(n)` per call and far too slow. Removing a feature from the middle of a list also shifts everything after it.

---

## Approach 2: Hash Map of Feature Objects

### Key Observation

Every method is addressed by `featureName`, and names are unique. A hash map from name to `Feature` turns every lookup into `O(1)`.

### The Two Classes

- **`Feature`** holds `requiredSubscription`, `requiredRegion` and `enabled`. Its `allows(userSubscription, userRegion)` method returns `true` when each rule is either empty or equal to the user's value.
- **`FeatureToggleService`** holds the map and implements the five methods.

### Walking Through the Methods

- **addFeature:** if the name is already in the map return `false`, else store a new disabled `Feature` and return `true`.
- **enableFeature / disableFeature:** look the feature up. If missing return `false`, else set `enabled` and return `true`.
- **removeFeature:** remove the name from the map and return whether something was removed.
- **isFeatureEnabled:** the feature must exist, be enabled, and `allows` must pass.

### Dry Run

| Call | Result | Why |
|:---|:---|:---|
| `addFeature("ultra-hd", "Premium", "IN")` | `true` | new name, stored disabled |
| `isFeatureEnabled("ultra-hd", "Premium", "IN")` | `false` | still disabled |
| `enableFeature("ultra-hd")` | `true` | now on |
| `isFeatureEnabled("ultra-hd", "Premium", "IN")` | `true` | both rules match |
| `isFeatureEnabled("ultra-hd", "premium", "IN")` | `false` | case-sensitive, "premium" is not "Premium" |
| `removeFeature("ultra-hd")` | `true` | gone |
| `enableFeature("ultra-hd")` | `false` | does not exist any more |

### Python Code

```python
class Feature:
    def __init__(self, requiredSubscription: str, requiredRegion: str):
        self.requiredSubscription = requiredSubscription
        self.requiredRegion = requiredRegion
        self.enabled = False

    # An empty rule allows everyone, otherwise the user's value must match exactly
    def allows(self, userSubscription: str, userRegion: str) -> bool:
        subscriptionOk = self.requiredSubscription == "" or self.requiredSubscription == userSubscription
        regionOk = self.requiredRegion == "" or self.requiredRegion == userRegion
        return subscriptionOk and regionOk


class FeatureToggleService:
    def __init__(self):
        # featureName -> its rules and on/off state
        self.features = {}

    def addFeature(self, featureName: str, requiredSubscription: str, requiredRegion: str) -> bool:
        if featureName in self.features:
            return False
        self.features[featureName] = Feature(requiredSubscription, requiredRegion)
        return True

    def enableFeature(self, featureName: str) -> bool:
        feature = self.features.get(featureName)
        if feature is None:
            return False
        feature.enabled = True
        return True

    def disableFeature(self, featureName: str) -> bool:
        feature = self.features.get(featureName)
        if feature is None:
            return False
        feature.enabled = False
        return True

    def removeFeature(self, featureName: str) -> bool:
        return self.features.pop(featureName, None) is not None

    def isFeatureEnabled(self, featureName: str, userSubscription: str, userRegion: str) -> bool:
        feature = self.features.get(featureName)
        return feature is not None and feature.enabled and feature.allows(userSubscription, userRegion)
```

### Complexity

- **Time:** `O(1)` on average for every method, plus the cost of hashing and comparing the strings.
- **Space:** `O(F)` for `F` stored features.
