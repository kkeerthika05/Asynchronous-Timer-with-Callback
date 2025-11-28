// Function to simulate a timer
function timer(duration, onComplete) {
  setTimeout(() => {
    onComplete(`Timer of ${duration} ms finished`);
  }, duration);
}

// Calling the timer function
timer(2000, function(message) {
  console.log(message);
});
