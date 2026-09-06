* Resilient expereince are designed to handle error or loading states intentionally
* Common failure modes
   * network failures
   * validation failures
   * permission failures
   * timeouts
* Loading patterns
   * spinners - best for short unknown durations
   * skeletons - used when layout is predictable
   * optimistic UI - updates interface as if action succeeded
* Recovery strategies
   * retries - give users a clear way to try again
   * fallback - offer an alternative
   * graceful degradation - keep the rest of experience usable even when one feature fails
* Keep error messaging specific to the user's intent