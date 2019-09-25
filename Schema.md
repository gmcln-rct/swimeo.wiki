Database Schema

Users

% Please add the following required packages to your document preamble:
% \usepackage{booktabs}
% \usepackage[table,xcdraw]{xcolor}
% If you use beamer only pass "xcolor=table" option, i.e. \documentclass[xcolor=table]{beamer}
\begin{table}[]
\begin{tabular}{@{}lll@{}}
\toprule
\multicolumn{1}{c}{\cellcolor[HTML]{FFFFFF}{\color[HTML]{68CBD0} \textbf{}}} & \multicolumn{1}{c}{{\color[HTML]{68CBD0} \textbf{data type}}} & \multicolumn{1}{c}{\cellcolor[HTML]{FFFFFF}{\color[HTML]{34CDF9} \textbf{details}}} \\ \midrule
\multicolumn{1}{|l|}{id}                                                     & \multicolumn{1}{l|}{integer}                                  & \multicolumn{1}{l|}{not null, primary key}                                          \\ \midrule
\multicolumn{1}{|l|}{username}                                               & \multicolumn{1}{l|}{string}                                   & \multicolumn{1}{l|}{not null, indexed, unique}                                      \\ \midrule
\multicolumn{1}{|l|}{email}                                                  & \multicolumn{1}{l|}{string}                                   & \multicolumn{1}{l|}{not null, indexed, unique}                                      \\ \midrule
\multicolumn{1}{|l|}{password\_digest}                                       & \multicolumn{1}{l|}{string}                                   & \multicolumn{1}{l|}{not null}                                                       \\ \midrule
\multicolumn{1}{|l|}{session\_token}                                         & \multicolumn{1}{l|}{string}                                   & \multicolumn{1}{l|}{not null, indexed, unique}                                      \\ \midrule
\multicolumn{1}{|l|}{created\_at}                                            & \multicolumn{1}{l|}{datetime}                                 & \multicolumn{1}{l|}{not null}                                                       \\ \midrule
updated\_at                                                                  & datetime                                                      & not null                                                                            \\ \bottomrule
\end{tabular}
\end{table}