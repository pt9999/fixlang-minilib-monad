## 0.15.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.2. Depends on minilib-common@0.17.0.

## 0.14.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.16.0.
- Added some doctests.

## 0.13.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0.
- Updated state_test.fix to reflect the specification changes in Fix v1.6.0.
  - A constant array in a function is now not necessarily unique.
- Reorganized imports using `fix edit explicit-import`.

## 0.12.1
### Changed
- Updated several testcases to reflect the specification changes in Fix v1.5.0.
  - The result of `24.0.to_string` is now "24.0" instead of "24.000000".  See https://github.com/tttmmmyyyy/fixlang/pull/670

## 0.12.0
### Changed
- Merged PR#2 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
- Upgraded to minilib-common@0.14.0.

## 0.11.5
### Changed
- Upgraded to minilib-common@0.13.2.
- Added `DEPRECATED` pragmas to following functions.
  - `Cont::lift_cont`
  - `Reader::read`
  - `Writer::write`
- Modified some code to remove the deprecation warnings.

## 0.11.4
### Changed
- Upgraded to minilib-common@0.13.1.

## 0.11.3
### Changed
- Utilized minilib-common@0.13.0.
- Minilib.Trait.Monoid: Changed signature of `mconcat`.
### Fixed
- Minilib.Trait.Monoid: Added testcases.

## 0.11.2
### Fixed
- Fixed problems which were found by `fix check` command.
- Minilib.Monad.Alt: Added testcases.

## 0.11.1
### Added
- Added Minilib.Monad.Free.

## 0.11.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0. Depends on minilib-common@0.12.0.

## 0.10.0
### Breaking Changes
- Minilib.Monad.Result: Changed the implementation of `MonadIOFailIF`, also changed its behavior.
  * For details, see document comment of the implementation of `MonadIOFailIF`.
### Added
- Minilib.Monad.Iden: Added `identity`, `run_identity`, `lift_identity`.
### Changed
- Minilib.Monad.Result: Added implementations of `MonadReaderIF`, `MonadStateIF`.
- Minilib.Monad.State: Updated document comments.

## 0.9.0
### Added
- Added Minilib.Monad.Alt.
- Minilib.Monad.Cont: Added `map_cont_t`, `map_cont`.
- Minilib.Monad.Result: Added `map_result_t`, `from_iofail`, `to_iofail`.

## 0.8.2
### Added
- Minilib.Monad.Cont: Added `eval_cont_t`, `eval_cont`, impls of `MonadIOIF`, `MonadIOFailIF`, `MonadError`.

## 0.8.0
### Removed
- Moved Minilib.Monad.Error, Minilib.Monad.IO to minilib-common.

## 0.7.6
### Added
- Added Minilib.Monad.Yield. `Yield` is a simple generator monad, as well as an iterator.
- Minilib.Monad.Reader: Add `asks` function.
- Minilib.Monad.Reader: Update documents.
- Minilib.Monad.State: Update documents.

## 0.7.4
### Added
- Minilib.Monad.State: Add `SVar`, which is a variable bound to a substate of the State monad.

## 0.7.1
### Changed
- Minilib.Monad.Iden: Make `Iden` an alias for `Std::Identity`.

## 0.7.0
### Changed
- Minilib.Monad.Iden: Rename `Identity` to `Iden` to avoid collisions against `Std::Identity`.
