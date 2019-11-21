# Testing

## Unit testing

Scripts embedded within this pipeline can be tested with `pytest`. Go within the tests sub-directory and run:

```{sh}
make all-unit-tests
```

Separate tests can be run on each script with:

```{sh}
make config-tests
make design-tests
```

## Smoke testing

The smoke tests are used for continuous integration, just go within the tests sub-directory and run:

```{sh}
make conda-tests
make ci-tests
```

## Continuous Integration

Automatic continuous integration is deployed see actions in github.