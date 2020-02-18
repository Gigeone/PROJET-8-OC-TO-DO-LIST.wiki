# Testing framework
The testing framework used is the Open Source Jasmine JavaScript Testing Framework. Jasmine allows for writing test in a behavior-driven development style and includes an assertion (expections) library and a test double (spy) library.

# Test location
All tests are contained in the file located at test/ControllerSpec.js. New tests can be added (and existing edited) in this file.

# Running the tests
The tests are easily run by opening the file test/SpecRunner.html in a browser.

# Screenshot showing the tests completed

# Test 1: Should show entries on startup

`it('should show entries on start-up', function () {
			// TODO: write test
			var todo = {title: 'my todo'};
			setUpModel([todo]);
			subject.setView('');
			expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});`

# Test 2: Should show active entries

# Test 3: Should show completed entries

# Test 4: Should highlight "All" filter by default

# Test 5: Should highlight "All" filter when switching to active view

# Test 6: Should toggle all todos to completed

# Test 7: Should update the view

# Test 8: Should add new todo to the view

# Test 9: Should remove an entry from the model
