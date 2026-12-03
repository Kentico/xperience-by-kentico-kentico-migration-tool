# Customization: Form Directors

> **Audience:** Developers customizing the workspace where migrated forms are placed.

Form directors (`FormDirectorBase`) set the target [workspace](https://docs.kentico.com/x/workspaces_xp) for each migrated form individually. Form directors can also create workspaces on the target instance during migration.

By default, forms are migrated to the workspace specified by the `TargetWorkspaceName` [configuration option](../../Migration.Tool.CLI/README.md#configuration). Use a form director to override the default and specify different the migration logic, for example, to make forms land in different workspaces, or to select the target workspace based on the properties of the source form.

The director does not have to override the default for every form. The forms that are not covered are migrated according to the default configuration option.

The workspaces set by a form director are applied on every migration, including the forms that already exist on the target instance. Other forms that exist on the target instance but are not covered by a director keep their current workspace.

## Create Form Directors

In the `Migration.Tool.Extensions/CommunityMigrations` folder, create a new file with a class that inherits from the `FormDirectorBase` class and override the `Direct(source, options)` method.

The method is called once for each form during the `--forms` migration.

- `source` - Provides the context of the migrated form:
  - `SourceForm` - The form on the source instance.
  - `SourceSite` - The site of the form on the source instance.
- `options` - Provides the methods for setting the workspace:
  - `OverrideWorkspace(name, displayName)` - Migrates the form to the workspace with the specified code name. If the workspace does not exist on the target instance, it is created with the specified display name. The display name is not used for workspaces that already exist.
  - `OverrideWorkspace(guid)` - Migrates the form to the existing workspace with the specified GUID. If no such workspace exists on the target instance, the form is not migrated and an error is logged.

You can see a sample in [SampleFormWorkspaceDirector.cs](../../Migration.Tool.Extensions/CommunityMigrations/SampleFormWorkspaceDirector.cs). The sample migrates the forms of each source site to a workspace named after the site:

```csharp
public class SampleFormWorkspaceDirector : FormDirectorBase
{
    public override void Direct(FormSource source, IFormActionProvider options)
    {
        if (source.SourceSite is { } site)
        {
            // Uses the SiteName as the code name for the workspace
            // and the SiteDisplayName as the display name for the workspace
            options.OverrideWorkspace(site.SiteName, site.SiteDisplayName);
        }
    }
}
```

## Registration

Register form directors in [Migration.Tool.Extensions/ServiceCollectionExtensions.cs](../../Migration.Tool.Extensions/ServiceCollectionExtensions.cs) as `FormDirectorBase` implementations, for example:

```csharp
services.AddTransient<FormDirectorBase, SampleFormWorkspaceDirector>();
```

> [!WARNING]
> After adding or updating form directors, rebuild the migration tool solution before running migration.

The tool calls all registered form directors for every form. If more than one of them sets a workspace for the same form, the last registered director takes precedence.

For general registration guidance across all customization types, see [Data Transformation Extensions](Data-Transformation-Extensions.md#registration).
