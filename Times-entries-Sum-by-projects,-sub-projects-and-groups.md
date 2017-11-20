`<% 
  begin_date = Date.today.beginning_of_month
  end_date   = Date.today.end_of_month
%>
<div class="autoscroll">
  <table class="list @issues">
    <thead>
      <tr>
        <% @query.inline_columns.each do |column| %>
          <%= column_header(column) %>
        <% end %>
      </tr>
    </thead>
    <tbody>
      <% project_or_children_project(@project).each do |project| -%>
          <tr class="group open">
            <td>
              <span class="expander" onclick="toggleRowGroup(this);">&nbsp;</span>
              <%= project.name%>
            </td>
            <td>
               <%= time_entries_by_project(project,begin_date, end_date) %>
            </td>
          </tr>
          <% project_groups(project).each do |group| -%>
              <tr class="group open">
                <td class="one_tab">
                  <span class="expander" onclick="toggleRowGroup(this);">&nbsp;</span>
                  <%= group.name%>
                </td>
                <td>
                    <%= time_entries_by_group(project,group,begin_date, end_date)%>
                </td>
              </tr>
          <% end -%>
      <% end -%>
    </tbody>
  </table>
</div>