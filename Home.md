# How to release
1. Update versions in `/cli/package.json`, `/lang/package.json`.
   - Don't forget to update the dependencies section in `/cli/package.json`.
2. Create a new release from [This page](https://github.com/csg-tokyo/bluescript/releases).
3. Merge an automatically created pull request to update website.
4. Check whether npm packages are updated from [This page](https://www.npmjs.com/~fmoon?activeTab=packages).
5. If necessary, deprecate previous npm versions.
   - `npm login`
   - `npm deprecate @bscript/cli@2.0.1 "message"` and `npm deprecate @bscript/lang@2.0.1 "message"`