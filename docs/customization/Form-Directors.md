# Customization: Form Directors

> **Audience:** Developers customizing the workspace where migrated forms are placed.

Form directors (`FormDirectorBase`) can set the target [workspace](https://docs.kentico.com/x/workspaces_xp) for each migrated form individually. Form directors are also able to create workspaces on the target instance during migration.

By default, forms are migrated to the workspace specified by the `TargetWorkspaceName` [configuration option](../../Migration.Tool.CLI/README.md#configuration). Use a form director to override the default and specify different migration logic, for example, to make forms land in different workspaces, or to select the target workspace based on the properties of the source form.

Forms without an explicitly assigned workspace are placed in the workspace defined by `TargetWorkspaceName` when first created on the target instance.

The workspaces set by a form director are applied on every migration run, including for forms that already exist on the target instance. Other existing forms, for which no director sets a workspace, keep their current workspace. Repeated form migrations also overwrite the other properties of all existing forms, such as the name, access settings and form fields, with the source values, and discard changes made to those forms on the target.

## Create Form Directors

In the `Migration.Tool.Extensions/CommunityMigrations` folder, create a new file with a class that inherits from the `FormDirectorBase` class and override the `Direct(source, options)` method.

The method is called once for each form during the `--forms` migration.

- `source` - Provides the context of the migrated form:
  - `SourceForm` - The form on the source instance.
  - `SourceSite` - The site of the form on the source instance.
- `options` - Provides the methods for setting the workspace:
  - `OverrideWorkspace(name, displayName)` - Migrates the form to the workspace with the specified code name (_name_ parameter). If the workspace does not exist on the target instance, it is created with the provided display name. You need to specify both, although the display name will have no effect for workspaces that already exist. The limit for both workspace code name and display name in Xperience by Kentico is 45 characters.
  - `OverrideWorkspace(guid)` - Migrates the form to the existing workspace with the specified GUID. If no such workspace exists on the target instance, the form and its data are not migrated and an error is logged. You can obtain the GUID on the target from the `WorkspaceInfo.WorkspaceGUID` property.

A director example that migrates the forms of each source site to a workspace named after the site:

```csharp
public class SampleFormWorkspaceDirector : FormDirectorBase
{
    public override void Direct(FormSource source, IFormActionProvider options)
    {
        if (source.SourceSite is { } site)
        {
            // Uses the SiteName as the code name for the workspace
            // and the SiteDisplayName as the display name for the workspace.
            // Both code name and display name are limited to 45 characters by Xperience.
            options.OverrideWorkspace(site.SiteName, site.SiteDisplayName);
        }
    }
}
```

You can see the sample in [SampleFormWorkspaceDirector.cs](../../Migration.Tool.Extensions/CommunityMigrations/SampleFormWorkspaceDirector.cs).

## Registration

Register form directors in [Migration.Tool.Extensions/ServiceCollectionExtensions.cs](../../Migration.Tool.Extensions/ServiceCollectionExtensions.cs) as `FormDirectorBase` implementations, for example:

```csharp
services.AddTransient<FormDirectorBase, SampleFormWorkspaceDirector>();
```

> [!WARNING]
> After adding or updating form directors, rebuild the migration tool solution before running migration.

The tool calls all registered form directors for every form. If more than one of them sets a workspace for the same form, the last registered director takes precedence.

For general registration guidance across all customization types, see [Data Transformation Extensions](Data-Transformation-Extensions.md#registration).
