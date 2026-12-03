================================================================ test session starts =================================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                                                                                    

tests/test_check.py::test_leaked_hash_is_found PASSED                                                                                          [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                                                     [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                                                            [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                                                                [ 50%]
tests/test_check.py::test_uppercase_hash_detected_as_leaked PASSED                                                                             [ 62%]
tests/test_check.py::test_hash_too_short_rejected PASSED                                                                                       [ 75%]
tests/test_check.py::test_non_hex_hash_rejected PASSED                                                                                         [ 87%]
tests/test_check.py::test_non_json_body_rejected PASSED                                                                                        [100%]

================================================================= 8 passed in 0.03s ==================================================================


po usuniciu lowe():

================================================================ test session starts =================================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                                                    

tests/test_check.py ....F...                                                                                                                   [100%]

====================================================================== FAILURES ======================================================================
_______________________________________________________ test_uppercase_hash_detected_as_leaked _______________________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_detected_as_leaked(client):
        resp = client.post("/check", json={"hash": LEAKED.upper()})
>       assert resp.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:29: AssertionError
============================================================== short test summary info ===============================================================
FAILED tests/test_check.py::test_uppercase_hash_detected_as_leaked - assert 400 == 200
============================================================ 1 failed, 7 passed in 0.05s =============================================================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"